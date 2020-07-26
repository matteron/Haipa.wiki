Haipa includes some basic logical components for conditionals and loops in the form of an `if` and `forEach` respectively.

### ForEach Component
Function signature:
```TypeScript
forEach<T>(input: T[], callback: (node: HaipaNode, value: T, index: number, array: T[]) => void): HaipaNode;
```

It's fairly similar to the native `Array.forEach` function, except that the first argument is the array you wish to loop through and the first parameter passed into the callback function is the tag, not the value.  The tag is the same tag which you called the `forEach` function on, so you do all your modifications on the tag.  I think a simple example explains everything far better than I can, so here ya go:

```JavaScript
h().ul(h()
	.forEach(arr, (tag, n, i) => {
		tag.li(h().txt(n));
	})
);
```

### If Component
Function Signature:
```TypeScript
if(condition: boolean, thenBranch: (node: HaipaNode) => void, elseBranch?: (node: HaipaNode) => void): HaipaNode;
```

The if component is very similar to typically conditional statements.  You pass in a boolean, then specify what actions you want performed on the node.  Optionally you can specify an else branch with the same syntax.  For an example:

```JavaScript
h().if(data.isImportantTitle,
	t => t.h1(h(data.title)),
	f => f.h3(h(data.title))
);
```