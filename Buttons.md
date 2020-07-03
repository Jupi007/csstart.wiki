Use the Button component to interact with the user with a graphical control element.

# Enable Button component

Buttons depend on [Tag](https://github.com/Jupiter007-43/csstart/wiki/Tags) component, so you also need to enable them.

Into **config/_config.scss**, set:

```
$options: (
    …
    'tags': true,
    'buttons': true, // Need tags enable
    …
);
```

# Usage

Add the `Button` class to create a Button:

```
<span class="Button">Button</span>
```
![Default light button](https://raw.githubusercontent.com/wiki/Jupiter007-43/csstart/images/buttons/default-button-light-theme.png)
![Default dark button](https://raw.githubusercontent.com/wiki/Jupiter007-43/csstart/images/buttons/default-button-dark-theme.png)

## Color variants

If you use the default components variants, Buttons come with these ones:

```
<span class="Button-success">Success button</span>
<span class="Button-info">Info button</span>
<span class="Button-warning">Warning button</span>
<span class="Button-danger">Danger button</span>

<span class="Button-red">Red button</span>
<span class="Button-orange">Orange button</span>
<span class="Button-yellow">Yellow button</span>
<span class="Button-green">Green button</span>
<span class="Button-blue">Blue button</span>
<span class="Button-light-blue">Light blue button</span>
<span class="Button-purple">Purple button</span>
<span class="Button-brown">Brown button</span>
```
![Buttons variants](https://raw.githubusercontent.com/wiki/Jupiter007-43/csstart/images/buttons/buttons-variants.png)

## Special variants

Buttons also come with some special variants which are particularly useful in a light/dark theme context.

### Light Buttons

Light Buttons always follow default dark theme components colors. You can use it on a dark background:

```
<span class="Button-light">Light button</span>
```
![Light button](https://raw.githubusercontent.com/wiki/Jupiter007-43/csstart/images/buttons/default-button-dark-theme.png)

### Dark Buttons

Dark Buttons always follow default light theme components colors. You can use it on a light background:

```
<span class="Button-dark">Dark button</span>
```
![Dark button](https://raw.githubusercontent.com/wiki/Jupiter007-43/csstart/images/buttons/default-button-light-theme.png)

### Inverted Buttons

Inverted Buttons follow default colors of the reverse theme (ex: it use dark theme colors on light context). You can use it as a child of a component which follow theme color:

```
<span class="Button-inverted">Inverted button</span>
```

### Ghost Buttons

Ghost Buttons has a transparent background but are the same size as other Buttons:

```
<span class="Button-ghost">Ghost button</span>
```

## Wired option

You can create wired buttons by adding `--wired` class option on **all** variants:

```
<span class="Button--wired">Wired button</span>
<span class="Button-success--wired">Wired success button</span>
<span class="Button-info--wired">Wired info button</span>
<span class="Button-warning--wired">Wired warning button</span>
<span class="Button-danger--wired">Wired danger button</span>
```

## Sizing

You can resize a Button by adding a size class option:

```
<span class="Button--xs">Extra small button</span>
<span class="Button--s">Small button</span>
<span class="Button">Button</span>
<span class="Button--l">Large button</span>
<span class="Button--xl">Extra large button</span>
