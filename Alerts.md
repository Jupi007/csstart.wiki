Use the Alert component for send feedback messages to users.

# Enable the Alert component

Into **config/_config.scss**, set:

```
$options: (
    …
    'alerts': true,
    …
);
```

# Usage

Add the `Alert` class to create an Alert:

```
<span class="Alert">Alert</span>
```

## Color variants

If you use the default components variants, Alerts come with these ones:

```
<span class="Alert-success">Success alert</span>
<span class="Alert-info">Info alert</span>
<span class="Alert-warning">Warning alert</span>
<span class="Alert-danger">Danger alert</span>

<span class="Alert-red">Red alert</span>
<span class="Alert-orange">Orange alert</span>
<span class="Alert-yellow">Yellow alert</span>
<span class="Alert-green">Green alert</span>
<span class="Alert-blue">Blue alert</span>
<span class="Alert-light-blue">Light blue alert</span>
<span class="Alert-purple">Purple alert</span>
<span class="Alert-brown">Brown alert</span>
```

## Special variants

Alert also comes with some special variants which are particularly useful in a light/dark theme context.

### Light Alert

Light Alert always follow default dark theme components colors. You can use it on a dark background:

```
<span class="Alert-light">Light alert</span>
```

### Dark Alert

Dark Alert always follow default light theme components colors. You can use it on a light background:

```
<span class="Alert-dark">Dark alert</span>
```

### Inverted Alert

Inverted Alert follow default colors of the reverse theme (ex: it use dark theme colors on light context).  You can use it as a child of a component which follow theme color:

```
<span class="Alert-inverted">Inverted alert</span>
```

### Ghost Alert

Ghost Alert has a transparent background but are the same size as other Alerts:

```
<span class="Alert-ghost">Ghost alert</span>
```
