The second issue chosen is [Ignore CDATA in HTML or option to ignore it](https://github.com/prettier/prettier/issues/16147).

The problem here is that in an html file the CDATA tag value gets formatted. This should not happen because the CDATA tag shows a code example of how someone should use a component surrounded by pre/code tags and it should be an "unformatted unescaped unstyled plain text".

The requirement for this issue is that there is an html file containing a CDATA file. Then the prettier formatting needs to be executed with the parser option "angular".

The solution is to find the place in the code where the tag gets formatted and skip the formatting only if it contains the CDATA tag. This leads to the result that after formatting the CDATA tag does not get changed. We also implemented a test with jest, following the contribution guidelines, and added it to our pull request.

The source code which needed to be changed was `src/language-html/printer-html.js` and more specific the function `genericPrint`. 

Finally, the pull request with the fix is [here](https://github.com/prettier/prettier/pull/16231).
