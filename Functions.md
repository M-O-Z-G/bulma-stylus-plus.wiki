Bulma Stylus Plus provide various new functions, and here're exapmles of usage.

---

### `listReverse`

Reverse a list.

#### Signature

`listReverse( $list )`

- `list`: list array.

<details>
	<summary><b>Example:</b></summary>

	```stylus
	$list= ('apple' 18 'orange' 'cherry' 100%)
	listReverse($list)
	```

	**Result:**

	```css
	=> (100% 'cherry' 'orange' 18 'apple')
	```

</details>

---

### `convertUnit`

Converts units dependently on `$body-size` and `$body-font-size`.

#### Signature

`convertUnit($value, $unit2[, $type])`

- `$value`: integer unit.
- `$unit2`: string. Any supported unit name or `''` = unitless, calculating as `em`.
- `$type`: string. Area of units to search. *Optional*. Default: `all`.

<details>
	<summary><b>Example:</b></summary>

	```stylus
	.foo
		font-size: convertUnit(24px, 'em');
	```

	**Result:**

	```css
	.foo {
		font-size: 1.5em;
	}
	```

</details>

---

### `lengthList`

Actual Stylus built-in `length` function works in a weird way with lists that contain <=1 item. This's just a fix for partial cases.

#### Signature

`lengthList(arguments)`

- `arguments`: list.

<details>
	<summary><b>Example:</b></summary>

	```stylus
	$arr= ('foo')
	$arr2= ('foo' 'bar' 'baz')
	$arrLength= lengthList($arr)
	$arr2Length= lengthList($arr2)
	```

	**Result:**

	```css
	$arrLength => 1
	$arr2Length => 3
	```

</details>

---

### `sanitizeName`

Converting units dependently on `$body-size` and `$body-font-size`.

#### Signature

`sanitizeName($name[, $symbol] `)

- `$name`: string.
- `$symbol`: string. Symbol to replace any invalid character. *Optional*. Default: `'-'`.

<details>
	<summary><b>Example:</b></summary>

	```stylus
	$select= '.foobar(?#)'
	.selector{sanitizeName($select)}custom
		font-size: 1em;
	.{sanitizeName($select, '')}
		font-size: 1em;
	```

	**Result:**

	```css
	.selector-foobar----custom {
		font-size: 1em;
	}
	.foobar {
		font-size: 1em;
	}
	```

</details>

---
