Some attributes have special typed parameters to help with the whole "static typing" idea of the library.  This will only naturally be exposed in TypeScript, but I believe VSCode will also auto-complete them for javascript files.

## [Document Encoding](https://github.com/matteron/Haipa/blob/master/src/types/document-encoding.type.ts)
A simple type that only specifies it's either `utf-8` or any string.

It's used by the `.charset` attribute and `.encoding` shortcut.

## [Language](https://github.com/matteron/Haipa/blob/master/src/types/language.type.ts)
Language codes as specific in [BCP47](https://www.ietf.org/rfc/bcp/bcp47.txt)

Used in the `.hrefLang`, `.lang`, and the `.systemLanguage` attributes.

## [Link](https://github.com/matteron/Haipa/blob/master/src/types/link.type.ts)

The link type is used to specify the... type of the link.  [MDN Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML/Link_types)

Used only in `.rel`

## [Viewport Width](https://github.com/matteron/Haipa/blob/master/src/types/viewport-width.type.ts)

Used in the `.viewport` shortcut.

---

All of the data types are available to view [here](https://github.com/matteron/Haipa/tree/master/src/types).