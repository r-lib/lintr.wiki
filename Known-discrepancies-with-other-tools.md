Besides {lintr}, a few other projects also aim to enforce the provisions of the Tidyverse style guide.

That said, the rules there are not exhaustive, and we have had to make some design choices that wound up being different to those other authors have made in similar situations.

This document aims to incrementally capture examples of these discrepancies.

Ultimately, we'd like {lintr} to build in enough flexibility to allow matching the other packages, but it's probably not possible to do so exhaustively.

## [air](https://posit-dev.github.io/air/)

### Indentation: Formulas [#2996](https://github.com/r-lib/lintr/issues/2996)

air (>=0.8.0) handles formulas (`~`) like comparison operations rather than like assignment operations with respect to indentation of arithmetic expressions.

<table><tr>
<th>lintr</th><th>air</th></tr>
<tr><td><pre lang = "r">
y ~
  var_1 +
    var_2 +
    var_3
</pre></td><td><pre lang = "r">
dt[,
  a
]
</pre></td></tr>
</table>

Notes:

- Versions of air <= 0.7.X agree with lintr
- lintr and air agree on indentation for multi line assignments and comparisons

<details> <summary> Assignment Code Example </summary>

```r
y <-
  var_1 +
  var_2 +
  var_3
```

</details>

<details> <summary> Comparison Code Example </summary>

```r
y <
  var_1 +
    var_2 +
    var_3
```
</details>

### Indentation: Non-function Parens Combined with Infix Operators [#2875](https://github.com/r-lib/lintr/issues/2875) [#2960](https://github.com/r-lib/lintr/issues/2960)



When a multi-line expression with line breaks at infix operators is surrounded by parens,
air puts the open paren on the same line text as the start of the expression and
indents the second line one level (two spaces). lintr does not accept this. If the expression starts
on the same line as the open paren, is expected to be indented three spaces.

<table><tr>
<th>lintr</th><th>air</th></tr>
<tr><td valign="top"><pre lang = "r">
(a +
  b +
  c)
</pre></td><td valign="top">
<pre lang = "r">
(a +
   b +
   c)
</pre>
or
<pre lang = "r">
(
  a +
    b +
    c
)
</pre>
</td></tr>
</table>

This applies not just to arithmetic operator, but to comparison, assignment, etc. that are surrounded by a parens.


## [{styler}](https://styler.r-lib.org/)
