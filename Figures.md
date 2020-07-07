Use the Figure component to styling HTML \<figure\> elements.

# Enable the Figure component

Into **config/_config.scss**, set:

```
$options: (
    …
    'figures': true,
    …
);
```

# Usage

Add the `figure` class on a \<figure\> element to styling it:
```
<figure class="Figure">
    ....
</figure>
```

Or add the `Afb` class to the parent element for defining an auto formatting bloc and styling all children:
```
<div class="Afb">
    <figure>
        ....
    </figure>
</div>
```

## Light variant

Images often look better on a dark background, so this component isn't dynamic. However, you can add the `-light` option to create a figure with a light background:

```
<figure class="Figure-light">
    ....
</figure>
```
