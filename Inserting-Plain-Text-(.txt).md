# Inserting Plain Text (.txt)

There are two ways to insert plain text in haipa, either by passing a string value into the node initializer function `h()` or calling the special component `.txt()`.  Passing strings into `h()` will insert the text before every other element, so if you'd like to compose plain text after other elements, use the `.txt()` function.

## Example
```JavaScript
const textBefore = h().div(h()
	.p(h('Inner Text')
		.b('Bold Text')
	)
);

const textAfter = h().div(h()
	.p(h()
		.b('Bold Text')
		.txt('Inner Text')
	)
);
```

Produces the following:
```HTML
<!-- Text Before -->
<div>
	<p>Inner Text<b>Bold Text</b></p>
</div>

<!-- Text After -->
<div>
	<p><b>Bold Text</b>Inner Text</p>
</div>
```