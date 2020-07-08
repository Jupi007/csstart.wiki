A Media is basically an image on the left with text on the right. It is a very common and useful pattern on the web.

# Enable the Media component

Into **config/_config.scss**, set:

```
$options: (
    …
    'media': true,
    …
);
```

# Usage

Add the `Media` class to create a Media:

```
<div class="Media">
    ...
</div>
```

## Anatomy

The Media component is composed of only two child, a figure (`media-figure` class) and a body (`media-body` class):

```
<div class="Media">
    <img src="..." alt="..." class="media-figure" />
    <div class="media-body">
        <p>
            ...
        </p>
    </div>
</div>
```

The `media-figure` will be **always** in first place. If you want to put it in last, use the `item-last` class (this is to avoid problem with figure margin).

# Advanced usage

The Media component is based on flexbox, so you can use flex utilities on it. Exemple:

```
<div class="Media">
    <img src="..." alt="..." class="media-figure as-center" />
    <div class="media-body">
        <p>
            ...
        </p>
    </div>
</div>
```
