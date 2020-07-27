In TypeScript, you can create extensions by the standard extension method syntax provided by TypeScript.  However there is an `@HaipaExtension()` decorator which keeps your code a little cleaner.

Here's the same example as before, a simple navigation link component, this time built in TypeScript.

```TypeScript
// haipaExt.ts
import { h } from 'haipa';
import { HaipaNode } from 'haipa/main/node';
import { HaipaExtension } from 'haipa/extensions/extension.decorator';

declare module 'haipa/main/node' {
	export interface HaipaNode {
		navIcon: () => HaipaNode;
	}
}

class NavIconExtension { // Name is unimportant.
	@HaipaExtension()
	navIcon(thisArg: HaipaNode): HaipaNode {
		return thisArg.li(h()
			.a(h().href(`/${name}.html`)
				.class(`navLink`)
				.i(h().class(`icon ...`))
				.span(h(name))
		);
	}
}

// template.ts
import './haipaExt.ts'
```

It's a little more code, but gives you a type safe way to extend Haipa.

> Please note, the `thisArg` parameter is replaced by the `HaipaNode`'s `this`.