## Stylesheet
```TypeScript
stylesheet(file: string): HaipaNode;
```
The stylesheet shortcut generates:
```HTML
<link rel="stylesheet" href="style.css" type="text/css"/>
```

## Encoding
```TypeScript
encoding(encoding?: DocumentEncoding): HaipaNode;
```
The encoding parameter is just an optional string.

By default it generates:
```HTML
<meta charset="utf-8"/>
```

## Viewport
```TypeScript
viewport(width?: ViewportWidth, initialScale?: number): HaipaNode;
```
Both parameters are optional.  `width` can be either `'device-width'` or a number.

By default it generates:
```HTML
<meta name="viewport" content="width=device-width, initial-scale=1"/>
```

## Font
```TypeScript
font(path: string): HaipaNode;
```
The font shortcut generates:
```HTML
<link rel="preload" as="font" type="font/woff2" href="test.woff2" crossOrigin="true"/>
```

## Description
```TypeScript
description(text: string): HaipaNode;
```
The description shortcut generates:
```HTML
<meta name="description" content="site description"/>
```

## Social Description
```TypeScript
socialDescription(text: string): HaipaNode;
```
The social description shortcut generates:
```HTML
<meta name="twitter:description" content="site description"/>
<meta name="og:description" content="site description"/>
```

## Social Title
```TypeScript
socialTitle(value: string): HaipaNode;
```
The social title shortcut generates:
```HTML
<meta name="twitter:title" content="site title"/>
<meta name="og:title" content="site title"/>
```
---

In case something new has been added, but the wiki hasn't been updated, you can view the all of them [here](https://github.com/matteron/Haipa/blob/master/src/extensions/components/shortcut.components.ts).