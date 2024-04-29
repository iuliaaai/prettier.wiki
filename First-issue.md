The first issue we chose is: [Print empty columns in markdown table](https://github.com/prettier/prettier/issues/15970).

This issue concerns formatting a table with prettier in the language markdown. The bug occurs when the last columns of a row in a table are empty. The requirement is to have a file written in markdown (so with the extension .md) and a table with empty last columns written in the markdown syntax but not yet formatted.<br>

For example, in the table given under this paragraph, the last column in the 3rd row is missing. In the code, the table was represented with 2 dimensional array X[i][j] where i is for the row, and j for the column. In this case, the length of the first two rows, X[0] and X[1] had in total 3 elements, and in the last one X[2] only 2 elements. This led to the result that the table wasn't correctly formatted because the last column after prettier was missing. The problem occurs also when multiple columns in a row are missing.

The fix we introduced is the following: Make the 2-dim array X always have the right number of columns. We fill up the empty columns in the array and this way the second dimension of the array always has the right amount of elements. This fix leads to correct results in case of one or multiple columns missing. We also implemented a test with jest, following the contribution guidelines, and added it to our pull request.

In the screenshot you can see the array before the fix:


![Screenshot from 2024-04-29 19-17-01](https://github.com/iuliaaai/prettier/assets/159020370/f6204a19-af43-4427-9265-20093e1a26ac)


And that is the array after the fix:


![Screenshot from 2024-04-29 19-23-58](https://github.com/iuliaaai/prettier/assets/159020370/13c7a3a3-72d4-4f9a-97f6-416bc654117c)


In the screenshot below you can see the input, then the result after the fix, and as last the result before the fix:
![Screenshot from 2024-04-29 19-10-46](https://github.com/iuliaaai/prettier/assets/159020370/ef41fb3d-98a8-4941-a5f5-a30f2851b6b0)

The source code which needed to be changed was `src/language-markdown/print/table.js` and more specific the function `printTable`.

Finally, the pull request with the fix is [here](https://github.com/prettier/prettier/pull/16231).