Bulma Stylus Plus provide various new mixins, and here're exapmles of usage.

---

### `fontFace`

Generate `@font-face` rules for external font.

#### Signature

`fontFace( $name, $filename[, $weight, $style, $formats, $path, $version, $svg-font-name, $local-font-name])`

- `$name`: String. Name of the font.
- `$filename`: String. Filename of the font with no extension.
- `$weight`: Literal or `false`. Any CSS [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) supported value.
- `$style`: Literal or `false`. Any CSS [font-style](https://developer.mozilla.org/en-US/docs/Web/CSS/font-style) supported value.
- `$formats`: Literal or list. The available types are: `woff`, `woff2`, `truetype`/`ttf`, `opentype`/`otf`, `embedded-opentype`, `svg`, `local`.
- `$path`: String. Path to the font file in any CSS supported format.
- `$version`: String or `false`. Adds version number to filepath to prevent load cached version. If `'random'` then ten-digit hash will be placed.
- `$svg-font-name`: String or `false`.
- `$local-font-name`: String or `false`.

<details>
<summary><b>Example:</b></summary>

```stylus
$font-path= "/assets/fonts/"
fontFace('Marxco Icons CS', 'marxco-icf', $version: 'random', $formats: svg ttf otf)
```

**Result:**

```css
@font-face {
	font-family: 'Marxco Icons CS';
	src: url("/assets/fonts/marxco-icf.otf?v=GsXSwHevzx") format("opentype"),
		url("/assets/fonts/marxco-icf.ttf?v=GsXSwHevzx") format("truetype"),
		url("/assets/fonts/marxco-icf.svg#Marxco Icons CS?v=GsXSwHevzx") format("svg");
}
```

</details>

---

### `mediaQuery`

Generate `@media` rules for external font.

#### Signature

`mediaQuery( $device[, $until, $orientation, $par, $custom])`

- `$device`: Unit. Pixel screen width size.
- `$until`: Boolean or Unit. If `true`, `$device` will be set as `max-width` instead `min-width`. If `unit`, additional `max-width` with `$until` will be set. *Optional*. Default: `false`.
- `$orientation`: Literal or `false`. `landscape` or `portrait`. If `false`, orientation rule will not be set. *Optional*. Default: `false`.
- `$par`: Float or `false`. If `false`,  `-webkit-device-pixel-ratio` rule will not be set.  *Optional*. Default: `false`.
- `$custom`: String or `false`. Additional string will be set in the end of line *Optional*. Default: `false`.

<details>
<summary><b>Example:</b></summary>

```stylus
$tablet= 769px
$desktop= 1024px
.foo
	+mediaQuery($tablet, $desktop)
		color: green
.foobar
	+mediaQuery(convertUnit(7em, 'px') - 1px, true, portrait, 1.5)
		color: green
.foobarbaz
	+mediaQuery(960px, false, $custom: 'print')
		color: green
```

**Result:**

```css
@media screen and (min-width:769px) and (max-width:1023px) {
	.foo { color:green; }
@media screen and (max-width: 111px) and (orientation: portrait), (-webkit-device-pixel-ratio: 1.5) {
	.foobar { color:green; }
@media screen and (min-width: 960px), print {
	.foobarbaz { color:green; }
```

</details>

---

### `selection`

Generate `::selection` rule for selector or globally.

#### Signature

`selection( [$sc, $sbgc])`

- `$sc`: Color. Font color of selected text. *Optional*. Default: `inherit`.
- `$sbgc`: Color. Background color of selected text. *Optional*. Default: `inherit`.

<details>
<summary><b>Example:</b></summary>

```stylus

selection(mintcream, $turquoise)

span
	selection(white)

.foobar
	selection(null)
```

**Result:**

```css
::selection {
	color: #f5fffa;
	background: #00d1b2;
}
span::selection {
	color: #fff;
	background: inherit;
}
.foobar::selection {
	background: inherit;
}
```

</details>

