The third issue chosen: [markdown: Underline incorrectly recognized as italic](https://github.com/prettier/prettier/issues/16160)

This issue occurs with some unescaped characters like an underline. The problem is that they get wrongly recognised as an italic styling.
The requirement is a markdown file with a word containing and underline. Here a playground to illustrate the issue: [playground](https://prettier.io/playground/#N4Igxg9gdgLgprEAuEBaABAZxgTwDZwA6hA+lAIYC2c6AvOgFQAmADngE4OFQbb5GkK1OuhKsOJbr1wEyVGvTFt2JEABoQEFjACW0TMlDl27CAHcACsYQGU5PGfI4DGgEbtyYANZwYAZXkAGR0oOGQAM3tMODcPb18-Fk8QgHNkGHYAVxiQaModdKycuAAPFjh2HWpYewAVCopKuFtIvGiNTFSCAEVMiHgIqJyAK0wSvy64Xv6wpFb2kABHPvgLUxZbEHJMVFC4Jn31EAzyHTxUgGEISkpyZC28PCPOqBSCAEEYDJ1XTNWK4KhQZtHIACxglDwAHVQTp4JgkmA4H4bHCdAA3OE4e5gTAuEDo7IASSgB1gfjAlW071Jfhks3mORYpmiUI8LHuzOaFXRYQ0IWi7Bga3IKVuwIWSXYgvut3YXiY5igR2ZIRgUJ0TBgoOQAA4AAwadhwZY6Y0isV3OZDDQwciuDVanVIABMGky0Vq9paNpAcEorn2ByYgXIr0yorgADEIOxbl9UvdyH8ICAAL5poA)


A fix was introduced in the branch: [https://github.com/iuliaaai/prettier/tree/bugfix/16160](https://github.com/iuliaaai/prettier/tree/bugfix/16160). Unfortunately, this fix works in this particular case, but it will at the same time break other specific cases. 
The new solution proposed is as an upgrade of the dependency [remark-parse](https://www.npmjs.com/package/remark-parse) library from version 8 to 11. This library will then correctly parse the text containing unescaped characters. 

There is already a pull request with the dependency upgrade here: [https://github.com/prettier/prettier/pull/13676](https://github.com/prettier/prettier/pull/13676).
