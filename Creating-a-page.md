To create a page, start by creating a new folder with the name of your page 

And copy pageTemplate into it as `📄 index.php`

## If you want to create a `hello` page
```
📂 New folder : /src/hello/

📄 Copy /src/pageTemplate.php to /src/hello/index.php
```

You can now edit the `index.php` file to create your page.

## Page layout

### mainContainer

```html
<div class="mainContainer">
    ...
</div>
```

The `mainContainer` div is used to fix the size of the `main` div and center it

### main

```html
<div class="mainContainer">
    <div class="main">
        ...
    </div>
</div>
```

The main div contains the main content of the page and the sidebar.

It contains two divs

- [`content`](#content) : the main content of the page
- [`sidebar`](#sidebar) : the sidebar of the page

### content

```html
<div class="mainContainer">
    <div class="main">
        <div class="content">
            ...
        </div>
    </div>
</div>
```

The content div contains the main content of the page.

### sidebar

```html
<div class="mainContainer">
    <div class="main">
        <div class="content">
            ...
        </div>
        <div class="sidebar">
            ...
        </div>
    </div>
</div>
```

The sidebar contains links about the current page, links to other pages, and projects.