---
myst:
  html_meta:
    "description": "Icon registration and resolving in Plone Classic UI"
    "property=og:description": "Icon registration and resolving in Plone Classic UI"
    "property=og:title": "Icon registration and resolving"
    "keywords": "Plone, Classic UI, classic-ui, icons, svg"
---

(classic-ui-icons-label)=

# Icons

This sections describes how to work with icons in Plone 6 Classic UI.
Examples include the following.

- Bootstrap icons
- SVG inline icons
- `Iconresolver`


(classic-ui-icons-bootstrap-label)=

## Bootstrap Icons

Bootstrap 5 is the default CSS framework in Plone 6.
Plone uses its icons.
Check out all the available Bootstrap icons at [icons.getbootstrap.com](https://icons.getbootstrap.com/).

Icons are shipped via `plone.staticresources`.
See the file [`resource-versions.json`](https://github.com/plone/plone.staticresources/blob/master/resource-versions.json) of the package to get the actual version of the icons in Plone.


(classic-ui-icons-registration-label)=

## Registration

Icons are registered in Plone's registry.
This provides an option to customize the content type and Plone UI icons by overriding icons via XML.
Plone ships with the following icon registrations by default.

- [Bootstrap](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_bootstrap.xml)
- [Content Type](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_contenttype.xml)
- [MIME type](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_mimetype.xml)
- [Language Flags](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_language_flags.xml)
- [Country Flags](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_country_flags.xml)
- [Plone](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_plone.xml)
- [Toolbar](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_toolbar.xml)

The icons above are made available as Plone resources.
For example, the icon registered as `lightning` has the resource path of `++plone++bootstrap-icons/lightning.svg`.
In XML, with its prefix, its full name is `plone.icon.lighting`.
One could register another icon set under a new name, for example `++plone++fontawesome-icons`, and override the registrations above to use them.


(classic-ui-icons-contextual-icons-label)=

## Contextual Icons

Plone defines contextual icons which are used in specific places in a website.
For example, we have an icon registered under the name `plone.icon.plone-copy` in `https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_plone.xml`.
It points to the bootstrap `clipboard-plus` icon `++plone++bootstrap-icons/clipboard-plus.svg`.
To use a different icon than the system default, you can override the registration for `plone.icon.plone-copy` with another icon path.


(classic-ui-icons-icon-expression-label)=

## Icon expression

- The field `icon_expr` is used again to define icons for actions, content types, and other purposes.
- Use the icon name for icon expressions.

Example:

```xml
<property name="icon_expr">string:list-check</property>
```

(classic-ui-icons-icon-resolver-label)=

## Icon resolver

The icon resolver takes an icon's name without the `plone.icon.` prefix, such as `plone-copy` or `align-center`.
It resolves the name to the URL of an actual icon.

```
http://localhost:8080/Plone/@@iconresolver/plone-copy
http://localhost:8080/Plone/@@iconresolver/align-center
```

Use the icon resolver to get an icon's URL or an inline icon (or tag).
The sections {ref}`classic-ui-icons-icon-resolver-get-icon-url-label` and {ref}`classic-ui-icons-icon-resolver-get-icon-tag-label` show how to do this via a Python expression.
The section {ref}`classic-ui-icons-icon-resolver-get-icon-tag-javascript-label` shows how to do this in JavaScript.


(classic-ui-icons-icon-resolver-get-icon-url-label)=

### Get an icon's URL via Python expression

The `url` method of the `@@iconresolver` view returns the actual URL to the SVG icon.
The icon resolver view is globally available in templates under the name `icons`.
This can be used in a template for an `img` tag:

```xml
<img class="custom-class"
    alt="foo"
    src="${python:icons.url('alarm')}" />
```


(classic-ui-icons-icon-resolver-get-icon-tag-label)=

### Get an inline icon (tag) via Python expression

The tag method is used with `tal:replace`.
It returns an SVG image.
Inline icons can be styled via CSS.
`tag_class` and `tag_alt` are used to pass in custom classes and an `alt` text.

```xml
<tal:icon
  tal:replace="structure python:icons.tag('alarm')" />

<tal:icon
  tal:replace="structure python:icons.tag('archive', tag_class='custom-class', tag_alt='foobar')" />
```


### Get inline icon (tag) in a template via traversal

```xml
<tal:icon tal:replace="structure icons/alarm" />
```


(classic-ui-icons-icon-resolver-get-icon-tag-javascript-label)=

### Get an inline icon (tag) in JavaScript

[Mockup](https://github.com/plone/mockup) provides the `resolveIcon` function in [`src/core/utils.js`](https://github.com/plone/mockup/blob/master/src/core/utils.js).
Use this function in the JavaScript code of your add-on.

Pass the icon's name without the `plone.icon.` prefix.
`resolveIcon` is an asynchronous function.
It returns the SVG markup of the icon as a string.
It returns an empty string when it can't find the icon.

```js
import utils from "@plone/mockup/src/core/utils";

const icon = await utils.resolveIcon("alarm");
if (icon) {
    document.querySelector(".my-button").insertAdjacentHTML("afterbegin", icon);
}
```

`resolveIcon` does the following.

-   It reads the URL of the site from the `data-portal-url` attribute of the `body` tag.
-   It requests the icon from `@@iconresolver` at that URL.
-   It caches the icon and requests it only once per page.
-   It falls back to Mockup's own icon map when the icon resolver isn't available.
    This is the case in the Mockup demo and in tests.

```{seealso}
{ref}`classic-ui-module-federation-in-mockup-label` describes how to create a JavaScript bundle for your add-on that can import from Mockup.
```

Without Mockup, request the icon from the icon resolver yourself.

```js
const baseUrl = document.body.dataset.portalUrl;
let icon = "";
if (baseUrl) {
    const response = await fetch(`${baseUrl}/@@iconresolver/alarm`);
    if (response.ok) {
        icon = await response.text();
    }
}
```


(classic-ui-icons-iconresolver-fallback-label)=

### Fallback

There is a Plone icon defined as `fallback` if the name of the icon cannot be found in the registry.

Fallbacks are grouped, such as [`mimetype icons`](https://github.com/plone/plone.staticresources/blob/master/src/plone/staticresources/profiles/default/registry/icons_mimetype.xml).

For example, the JPEG icon is in this group, as well as the `mimetype` group, and is named `mimetype-image/jpeg`.
You can also register specific image icons.
If there is no specific icon in that group, then `mimetype-image` is used as the fallback.
