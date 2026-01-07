Besides {lintr}, a few other projects also aim to enforce the provisions of the Tidyverse style guide.

That said, the rules there are not exhaustive, and we have had to make some design choices that wound up being different to those other authors have made in similar situations.

This document aims to incrementally capture examples of these discrepancies.

Ultimately, we'd like {lintr} to build in enough flexibility to allow matching the other packages, but it's probably not possible to do so exhaustively.

## [air](https://posit-dev.github.io/air/)

### Indentation of Multi-line Formulas [#2996](https://github.com/r-lib/lintr/issues/2996)

air (>=0.8.0) handles formula (`~`) like comparison operators rather than like assignment operators.

<table><tr>
<th>lintr</th><th>air</th></tr>
<tr><td><pre lang = "r">
y ~
  var_1 +
    var_2 +
    var_3
</pre></td><td><pre lang = "r">
y ~
  var_1 +
  var_2 +
  var_3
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

## [{styler}](https://styler.r-lib.org/)
