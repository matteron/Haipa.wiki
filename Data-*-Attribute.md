The only special case attribute, is the `data-*` attribute.  Really, it just has an extra parameter to specify the key of the attribute.

The function signature is as follows.
```JavaScript
data(key: string, value: string): HaipaNode
```

So calling `.data('test', 'hello world')` will generate `data-test="hello world"`.