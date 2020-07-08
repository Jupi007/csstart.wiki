Use the Blockquote component to styling HTML \<blockquote\> elements.

# Enable the Blockquote component

Into **config/_config.scss**, set:

```
$options: (
    …
    'blockquotes': true,
    …
);
```

# Usage

Add the `blockquote` class on a \<blockquote\> element to styling it:
```
<blockquote class="Blockquote">
    ....
</blockquote>
```

Or add the `Afb` class to the parent element for defining an auto formatting bloc and styling all children:
```
<div class="Afb">
    <blockquote>
        ....
    </blockquote>
</div>
```

## Citation

Blockquote citation are also styled. For this add a HTML \<cite\> element as direct child of the blockquote:

```
<blockquote class="Blockquote" cite="http://developer.mozilla.org">
    ....
    <cite>Mozilla Developer Network</cite>
</blockquote>
```

## Special variants

Blockquote comes with some special variants which are particularly useful in a light/dark theme context.

### Light Blockquote

Light Blockquote always follow default light theme components colors. You can use it on a light background:

```
<blockquote class="Blockquote-light">
    ...
</blockquote>
```

### Dark Blockquote

Dark Blockquote always follow default dark theme components colors. You can use it on a dark background:

```
<blockquote class="Blockquote-dark">
    ...
</blockquote>
```

### Inverted Blockquote

Inverted Blockquote follow default colors of the reverse theme (ex: it use dark theme colors on light context).  You can use it as a child of a component which follow theme color:

```
<blockquote class="Blockquote-inverted">
    ...
</blockquote>
```
