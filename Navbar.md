## Navbar

There are 3 php functions to create the navbar:

Start with the `navbarStart()` function:

```php
navbarStart();
```

Then for every link you want to add, use the `navbarButton()` function:

```php
navbarStart();
navbarButton('Text', '/link/to/page', 'image.png');
```

The image is optional, and have to be in /assets, specify only the file name.

After that, you can use the `navbarEnd()` function:

```php
navbarStart();
navbarButton('Text', '/link/to/page', 'image.png');
navbarEnd();
```

![](images/navbar.png)