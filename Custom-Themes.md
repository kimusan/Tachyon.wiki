Tachyon does support custom CSS themes.

The place where the theme should be is `[root]/themes` where `[root]` is the root of your Tachyon installation (see below for Nextcloud).

So if you have something like `/home/webmail/public_html/tachyon/v/<version>/`
The custom themes should be in `/home/webmail/public_html/themes/`.

In there create a theme folder with file `styles.css`.<br>
Like: `[root]/themes/[themename]/styles.css`.<br>
You can copy the content of https://github.com/kimusan/Tachyon/blob/master/tachyon/v/0.0.0/themes/example.css as a start for your custom theme. Or copy from https://github.com/kimusan/Tachyon/blob/master/tachyon/v/0.0.0/themes/Snappymail/styles.css, the theme called Default before the next release.

You can also use images like:
```css
	--main-bg-image: url("images/background.jpg");
```
And store the image as `[root]/themes/[themename]/images/background.jpg`

Every other modification of the Tachyon UI that can't be done in CSS has to be realized with a plugin. Plugins allow you for example to inject JS Code at the right time. Have a look at the [Developer Documentation](https://github.com/kimusan/Tachyon/wiki/Developer-Documentation#javascript-inside-your-plugin) for more information about this topic.

# Colour palettes

A theme can offer several colour palettes, for example the same layout in blue, green and plum. People pick one under Settings → Themes, where a row of swatches appears under the theme picker, and an administrator sets the default under General, below the theme. The bundled Modern theme is a complete example, with seven palettes, each with a dark mode.

Palettes arrive with the next release.

List the palettes in a `theme.json` next to `styles.css`:

```json
{
	"default": "blue",
	"accents": {
		"blue":  { "name": "Blue",  "swatch": "#3b55e6" },
		"green": { "name": "Green", "swatch": "#1f7a5c" }
	}
}
```

* The key is the palette's id: lower case letters, digits and `-`, up to 32 characters.
* `name` is what the settings screen shows, up to 40 characters of plain text.
* `swatch` is the colour of its swatch, as `#rgb` or `#rrggbb`.
* `default` is the palette used until someone picks one. When it is missing or not in the list, the first palette is the default.

A palette that breaks any of these rules is left out, and a warning naming it goes to the log, so check the log when one does not show up.

The chosen id is set on `<html>` as `data-accent`, and switching palette changes only that attribute; the stylesheet stays as it is. So the palette is just another set of CSS variables. Give each palette its own block, once for light, once for the dark mode picked in Tachyon and once for a system set to dark:

```css
:root[data-accent="green"] { --link-color: #1f7a5c; }
:root[data-accent="green"][data-color-scheme="dark"] { --link-color: #3fcf9f; }
@media (prefers-color-scheme: dark) {
	:root[data-accent="green"]:not([data-color-scheme="light"]) { --link-color: #3fcf9f; }
}
```

Keep the default palette's colours in the plain `:root` rules as well, so the page looks right before the attribute is set. In Nextcloud the attribute is only set once the app has started.

Palettes work for the bundled themes and for custom themes in `[root]/themes`. They are not read for themes in Nextcloud's own `themes` folder.

# Add a custom image to the login page
RainLoop had "premium features" like branding options. If you would like to use your company logo on the login page you can create your own custom theme and add something like this to your .css file:
```css
#V-Login .descWrapper {
	background: url('/path/to/custom/logo.png');
	overflow: hidden;
	text-indent: -100em;
}
```

# Problems with caching
Because Tachyon caches your images and stylesheet, you need to clear up caches to be able to see changes immediately after editing `styles.css` as well as any other resources of your custom theme.
Example if you are using apache:
```bash
rm -rf /home/webmail/public_html/data/_data_/_default_/cache && apachectl reload
```

# Nextcloud

Place your custom theme at /var/www/html/themes/{YOUR_THEME}/tachyon/

`tachyon` folder should contain

    style.css
    preview.png

In the admin settings of tachyon, and in a user's `settings_local`, you can refer to this theme as `YOUR_THEME@custom`

Read https://github.com/kimusan/Tachyon/issues/875, https://github.com/kimusan/Tachyon/pull/629#issuecomment-1752025230


# Modify HTML templates
This is not possible due to how templates are created and your theme will crash when there are modifications in the core.

Instead, you could write a plugin/extension that modifies templates using the JavaScript `rl-view-model.create` event.
For examples you can look at the:
* Avatars extension modifies the MessageList and Message view templates to inject graphics.
  https://github.com/kimusan/Tachyon/blob/master/plugins/avatars/avatars.js#L189
* Nextcloud extension modifies menus and composer window.
  https://github.com/kimusan/Tachyon/blob/master/plugins/nextcloud/js/composer.js
