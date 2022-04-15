# Global.css

## box

```css
.box {
    background-color: var(--color2);
    padding: 10px;
    border-radius: var(--radius);
}
```

![](images/box.png)

## glowing

```css
div .glowing {
    box-shadow: 0 0 5px var(--color3);
    border: 1px solid var(--color3);
}
```

![](images/glowing-box.png)

## section

```css
h1 .section {
    text-align: center;
    font-size: 35px;
    text-shadow: 0 0 1px var(--color3), 0 0 2px var(--color3), 0 0 4px var(--color3), 0 0 5px var(--color3), 0 0 10px var(--color3);
    font-weight: bold;
}
```

![](images/section.png)

# Layout.css

## sideBarTitle

```css
.sideBarTitle {
    width: 100%;
    padding: 2px;
    margin-bottom: 15px;
}
```

![](images/sideBarTitle.png)

## links

```css
.links {
    display: flex;
    flex-direction: column;
}

.links a {
    display: inline-flex;
    align-items: center;
    width: fit-content;
    margin: 2px;
}

.links img {
    height: 20px;
    margin-right: 6px;
}
```

![](images/links.png)

## titleBox

```css
.titleBox {
    display: flex;
    justify-content: center;
}
```

```html
<div class="titleBox">
    <h1 class="section">This is a title</h1>
</div>
```

![](images/titleBox.png)

