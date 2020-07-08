CSStart Card component is heavily inspired by Bootstrap Cards.

# Enable the Card component

Into **config/_config.scss**, set:

```
$options: (
    …
    'cards': true,
    …
);
```

# Usage

Add the `Card` class to create a Card:

```
<div class="Card">
    ...
</div>
```

The best way to use some Cards is with a Grid:

```
<div class="Grid-auto has-gutter">
    <div class="Card">
        ...
    </div>
    <div class="Card">
        ...
    </div>
    <div class="Card">
        ...
    </div>
    ...
</div>
```

## Anatomy

The main part of a Card is the body. You can define it by adding the `card-body` class:

```
<div class="Card">
    <div class="card-body">
        ...
    </div>
</div>
```

### Figure

Add a full-width image to a Card by insert an img HTML element with the `card-figure` class:

```
<div class="Card">
    <img src="img.jpg" alt="An image into a Card" class="card-figure" />
    <div class="card-body">
        ...
    </div>
</div>
```

### Title

You can add a title and a subtitle to your card by adding the `card-title` or the `card-subtitle` class on any HTML element of a Card (into the `card-body`):

```
<div class="Card">
    <div class="card-body">
        <h3 class="card-title">
            Card title
            <small class="card-subtitle">subtitle</small>
        </h3>
        ...
    </div>
</div>
```

## Link

Using the `Card` class on an \<a\> HTML element or by adding the `--link` option, the Card becomes interactive (a box-shadow appears on hover and focus):

```
<a href="#" class="Card">
    ...
</a>
```

```
<div class="Card--link">
    ...
</div>
```
