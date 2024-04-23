The first issue we chose is: [Print empty columns in markdown table](https://github.com/prettier/prettier/issues/15970).

Example table 
This issue concerns formatting a table with prettier in the language markdown. The bug occurs when the last columns of a row in a table are empty. The requirement is to have a file written in markdown (so with the extension .md) and a table with empty last columns written in the markdown syntax but not yet formatted.
For example, in the table under the last column in the 3rd row is not given. In the code this was represented with 2 dimensional array X[i][j]. In this case, the length of X[0] and X[1] had in total 3 elements, and in the last one X[2] only 2. This led to the result that the table wasn't correctly formatted because the last column after prettier was missing. The problem occurs also when multiple columns in a row are missing.

a | b |c
a | b | c
a | b

The fix we introduced is the following: Make the 2-dim array X to always have the right number of columns. We fill up the empty columns in the array and this way the second dimension of the array always has right amount of elements. This fix lead to correct results in case of one or multiple columns missing. We also implemented a test with jest following the contribution guidelines and added it to our pull request.

The source code which needed to be changed was `src/language-markdown/print/table.js` and more specific the function `printTable`.

Finally, the pull request with the fix is [here](https://github.com/prettier/prettier/pull/16231).