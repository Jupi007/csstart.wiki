Use the Tag component for count and labeling.

# Enable Tag component

Into **config/_config.scss**, set:

```
$options: (
    …
    'tags': true,
    …
);
```

# Usage

Add the `Tag` class to create a Tag:

```
<span class="Tag">Tag</span>
```

## Color variants

If you use the default components variants, Tags come with these ones:

```
<span class="Tag-success">Success tag</span>
<span class="Tag-info">Info tag</span>
<span class="Tag-warning">Warning tag</span>
<span class="Tag-danger">Danger tag</span>

<span class="Tag-red">Red tag</span>
<span class="Tag-orange">Orange tag</span>
<span class="Tag-yellow">Yellow tag</span>
<span class="Tag-green">Green tag</span>
<span class="Tag-blue">Blue tag</span>
<span class="Tag-light-blue">Light blue tag</span>
<span class="Tag-purple">Purple tag</span>
<span class="Tag-brown">Brown tag</span>
```

## Special variants

Tags also come with some special variants which are particularly useful in a light/dark theme context.

### Light Tags

Light Tags always follow default dark theme components colors. You can use it on a dark background:

```
<span class="Tag-light">Light tag</span>
```

### Dark Tags

Dark Tags always follow default light theme components colors. You can use it on a light background:

```
<span class="Tag-dark">Dark tag</span>
```

### Inverted Tags

Inverted Tags follow default colors of the reverse theme (ex: it use dark theme colors on light context):

```
<span class="Tag-inverted">Inverted tag</span>
```

### Ghost Tags

Ghost Tags has a transparent background but are the same size as other Tags. You can use it as a child of a component which follow theme color:

```
<span class="Tag-ghost">Ghost tag</span>
```

## Wired option

You can create wired tags by adding `--wired` class option on **all** variants:

```
<span class="Tag--wired">Wired tag</span>
<span class="Tag-success--wired">Wired success tag</span>
<span class="Tag-info--wired">Wired info tag</span>
<span class="Tag-warning--wired">Wired warning tag</span>
<span class="Tag-danger--wired">Wired danger tag</span>
```

## Sizing

You can resize a Tag by adding a size class option:

```
<span class="Tag">Tag</span>
<span class="Tag--l">Large tag</span>
<span class="Tag--xl">Extra large tag</span>
```
# Link and button tag

When using the Tag component on a `<a>` or a `<button>`, it becomes interactive (background change on hover, focus and active):

```
<a href="#" class="Tag">Link tag</a>
<button class="Tag">Button tag</button>
```