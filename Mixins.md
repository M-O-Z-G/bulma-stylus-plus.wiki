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
