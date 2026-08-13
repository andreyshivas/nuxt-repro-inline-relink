# The inlined stylesheet's `<link>` is re-added at hydration

Minimal reproduction: with `features.inlineStyles` enabled (the default), Nuxt inlines a
page's CSS and drops its `<link rel="stylesheet">` from the manifest — and then Vite's
preload helper adds the link back during hydration. The file is downloaded anyway, the
same rules end up in the CSSOM twice, and the late copy sits near the end of `<head>`.

Nothing exotic here: two pages, each with a `<style>` block, no components, no modules,
stock config, **released Nuxt 4.5.2**.

## Steps

```bash
pnpm install
pnpm build
node .output/server/index.mjs
```

The SSR response is exactly what the deduplication promises — styles inlined, no link:

```bash
curl -s http://localhost:3000/ | grep -o '<style>[^<]*styled-box[^<]*'
# <style>.styled-box{--repro-token:inlined;color:#fff;background:#639;padding:20px}

curl -s http://localhost:3000/ | grep -o '<link rel="stylesheet"[^>]*>'
# (empty — no stylesheet links at all)
```

Now open <http://localhost:3000/> in a browser and look at the network panel and at
`document.styleSheets`.

## What actually happens

Measured 3 s after load, plain hydration of the server-rendered page — no client-side
navigation involved:

| | value |
| --- | --- |
| inserted at hydration | `<link rel="stylesheet" href="/_nuxt/pages.<hash>.css">`, at ~72 ms |
| downloaded | `pages.<hash>.css`, 375 bytes |
| stylesheets containing `.styled-box` | `inline` **and** `pages.<hash>.css` — the rule is present twice |
| position of the inline `<style>` in `<head>` | 4th of 12 children |
| position of the re-added `<link>` | 10th of 12 |

```js
> [...document.styleSheets]
    .filter(s => [...s.cssRules].some(r => r.selectorText === '.styled-box'))
    .map(s => s.href ? s.href.split('/').pop() : 'inline')
['inline', 'pages.<hash>.css']
```

(`other.<hash>.css` also shows up in the network panel — that is the linked route being
prefetched, which is expected and unrelated.)

## Why

Vite's preload helper (`packages/vite/src/node/plugins/importAnalysisBuild.ts`) decides
whether a CSS dependency is already present by scanning for a matching `<link>`:

```js
const isCss = dep.endsWith('.css')
for (let i = links.length - 1; i >= 0; i--) {
  const link = links[i]
  if (link.href === dep && (!isCss || link.rel === 'stylesheet')) return
}
const link = document.createElement('link')
link.rel = isCss ? 'stylesheet' : scriptRel
...
document.head.appendChild(link)
if (isCss) return new Promise((res, rej) => { link.addEventListener('load', res); ... })
```

It cannot see an inlined `<style>` — the check predates inlining and was only ever meant
to spot SSR-emitted `<link>` elements ([vitejs/vite#1734](https://github.com/vitejs/vite/pull/1734)).
Three consequences follow: the file is fetched, `appendChild` puts the copy at the end of
`<head>`, and the chunk waits for that download's `load` event before executing.
