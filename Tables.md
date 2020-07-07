Use the Table component to styling HTML \<table\> elements.

# Enable the Table component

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

### Light Table

Light Table always follow default dark theme components colors. You can use it on a dark background:

```
<table class="Table-light">
    ...
</table>
```

### Dark Table

Dark Table always follow default light theme components colors. You can use it on a light background:

```
<table class="Table-dark">
    ...
</table>
```

### Inverted Table

Inverted Table follow default colors of the reverse theme (ex: it use dark theme colors on light context).  You can use it as a child of a component which follow theme color:

```
<table class="Table-inverted">
    ...
</table>
```

## Options

### Slim Table

Add the `--slim` option to reduce cells padding:

```
<table class="Table--slim">
    ...
</table>
```

### Fixed Table layout

Add the `--fixed` option to set the layout algorithm to fixed (default auto):

```
<table class="Table--fixed">
    ...
</table>
```
