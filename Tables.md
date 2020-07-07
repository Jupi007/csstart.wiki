Use the Table component to styling HTML <table> elements.

# Enable Table component

Into **config/_config.scss**, set:

```
$options: (
    …
    'tables': true,
    …
);
```

# Usage

Add the `Table` class on a \<table\> element to styling it:
```
<table class="Table">
    ...
</table>
```

Or add the `Afb` class to the parent element for defining an auto formatting bloc and styling all children:
```
<div class="Afb">
    <table>
        ...
    </table>
</div>
```

## Special variants

Table comes with some special variants which are particularly useful in a light/dark theme context.