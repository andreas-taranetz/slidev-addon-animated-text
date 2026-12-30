# slidev-addon-animated-text

Slidev addon exposing an `<animated-text>` component powered by [Tegaki](https://tegaki.ink/).

See the example here [andreas-taranetz.github.io/slidev-addon-animated-text/](https://andreas-taranetz.github.io/slidev-addon-animated-text/)

## Install

```bash
npm i slidev-addon-animated-text
```

## Use In A Deck

Add the addon in your `slides.md` frontmatter:

```yaml
---
addons:
  - slidev-addon-animated-text
---
```

Then use the component directly in your slides:

```html
<animated-text text="Hello World!" />
```

## Built-In Fonts

The component supports the built-in Tegaki font bundles via the `font` prop:

- `caveat`
- `italianno`
- `tangerine`
- `parisienne`

These fonts are bundled with the addon, so they work when `slidev-addon-animated-text` is installed from another Slidev deck as well.

Example:

```html
<animated-text text="Hello World!" font="italianno" />
```

You can also register any [generated Tegaki](https://tegaki.ink/studio/) font bundle from your own deck and use it through the `font` prop, or set it as the new default using `setDefaultFont`:

```html
// setup/main.ts
import { defineAppSetup } from '@slidev/types';
import comicNeueBundle from './comic-neue/bundle.ts';
import { registerFontBundle, setDefaultFont } from 'slidev-addon-animated-text/fontRegistry';

export default defineAppSetup(() => {
  registerFontBundle('comic-neue', comicNeueBundle);
  setDefaultFont('comic-neue');
});
```

```
// slides.md
<animated-text text="Hello World"/>
```

The generated bundle files stay in your Slidev project, for example under `./comic-neue/`.

## Props

The component exposes the common Tegaki renderer options plus a few addon-level conveniences.

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `text` | `string` | required | Text to render |
| `font` | `string` | configured default or `caveat` | Built-in or registered Tegaki font bundle name |
| `font-bundle` | `object` | `undefined` | Custom Tegaki font bundle, overrides `font` |
| `speed` | `number` | `1` | Simple playback speed control |
| `loop` | `boolean` | `false` | Loop the animation |
| `delay` | `number` | `0` | Delay before animation start in seconds |
| `time` | `number \| string \| object` | `undefined` | Advanced Tegaki time control override (seconds, `'50%'`, `'css'`, or config object). Takes precedence over `speed`, `loop`, and `delay` |
| `plugins` | `array \| string` | `undefined` | Tegaki plugins (`glow`, `taper`, `strokeGradient`, `globalGradient`, `variation`, `boil`, `annotate` are pre-registered by name) |
| `pressure` | `number` | `undefined` | Pen pressure width strength (`0`–`1`, default `1`) |
| `reduced-motion` | `'never' \| 'user' \| 'always'` | `undefined` | How uncontrolled playback handles `prefers-reduced-motion` |
| `seed` | `number \| 'random'` | `undefined` | Random seed for deterministic or per-mount plugin variation |
| `effects` | `object` | `undefined` | Deprecated Tegaki 0.x compatibility shim; prefer `plugins` and `pressure` |
| `quality` | `object` | `{ pixelRatio: 2 }` | Tegaki quality config. The addon defaults to 2x supersampling for sharper canvas text |
| `timing` | `object` | `undefined` | Tegaki timing config |
| `show-overlay` | `boolean` | `false` | Shows the text overlay for debugging |
| `on-complete` | `function` | `undefined` | Completion callback |
| `on-change-timeline` | `function` | `undefined` | Callback invoked when the animation timeline changes |
| `direction` | `string` | `undefined` | Text direction |
| `shaper` | `boolean` | `undefined` | Enable or disable HarfBuzz text shaping |
| `fallback-font` | `string` | `undefined` | CSS font-family list for characters outside the bundle |

## Examples

Explicit font override:

```html
<animated-text text="Hello World this fits" font="comic-neue" />
```

```html
<h2 style="font-size: 56px; line-height: 1;">
  <animated-text
    text="Fast loop"
    font="tangerine"
    :speed="2"
    :loop="true"
  />
</h2>
```

```html
<animated-text
  text="Fancy effects"
  font="parisienne"
  :plugins="[['glow', { radius: '8px', color: '#00ccff' }], ['strokeGradient', {}]]"
/>
```

Sharpen or relax Tegaki's canvas rendering quality:

```html
<animated-text
  text="Sharper text"
  :quality="{ pixelRatio: 3 }"
/>
```

`pixelRatio` increases the internal canvas resolution. Higher values usually look crisper, but they also cost more GPU/CPU time.

Advanced `time` override example:

```html
<animated-text
  text="Start late"
  :time="{ mode: 'uncontrolled', initialTime: 0.4, delay: 0.3, speed: 1.2, loop: true }"
/>
```
