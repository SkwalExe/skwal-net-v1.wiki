## Importing css and js files

To import css and js files, please use the `css()` and `js()` php functions.

You have to use these function to prevent the browser from caching the files.

exemple :

```php
# Importing css files
css('style', 'global', 'mycss');

# Importing js files
js('script', 'global', 'myjs');
```

Do **not** add the `.css` or `.js` extension to the files.

The css and js files are stored in the `/css/` and `/js/` folders.