# The `lamarkdown.ext.markers` extension

This extension enables a CSS hack, useful in particular for styling \<ol> and \<ul> elements generated from Markdown lists. These elements have no direct representation in `.md` files, and so there is nothing (normally) to attach attributes to, even with the `attr_list` `{...}` syntax.

The markers extension recognises one-line blocks of the form `/{...}`. It makes the resulting elements invisible (with the CSS declaration `display: none`). However, you can attach attributes to them, and if placed before a list, you can style the list using the CSS sibling selector `+`.

* By default if you have no build files;

* If any of your build files specify `doc()`:
    ```python
    import lamarkdown as la
    la.doc()
    ```

* If any of your build files pass `lamarkdown.ext.markers` to `extension()` or `extensions()`.
    ```python
    import lamarkdown as la
    la.extension('lamarkdown.ext.markers')
    ```

## Example usage

The `doc()` function provides CSS rules to enable alphabetical or Roman numbering (in place of Arabic numerals). To make use of this, create a marker that specifies the `alpha` or `roman` CSS classes:

```python
import lamarkdown as la
la.doc()
```
```markdown
# Markdown Document

/{.alpha}

1. First list element, shown as (a)
2. Second list element, shown as (b)
3. etc.

/{.roman}

1. First list element, shown as (i)
2. Second list element, shown as (ii)
3. etc.
```

The numbers 1, 2 and 3 are still required in the above markdown to create the list in the first place, but the actual HTML will display (a), (b), (c); or (i), (ii), (iii); etc.

You can exert more arbitrary control my specifying CSS rules yourself:

```python
import lamarkdown as la
la.extensions('lamarkdown.ext.markers')
la.css('''
    .boxed + ul, .boxed + ol {
        border: 1px solid black;
    }
''')
```
```markdown
# Markdown Document

/{.boxed}

1. First list element
2. Second list element
3. etc.

The above list appears inside a box.
```
