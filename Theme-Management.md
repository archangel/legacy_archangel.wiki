## Layouts

Theme layouts are found in `app/themes/[THEME_NAME]/views/layouts/`.

There are three layouts files that are _required_ for each theme; `admin.html.erb`, `auth.html.erb` and `frontend.html.erb`

Layouts use the ERB template engine. [HAML](https://github.com/indirect/haml-rails), [Slim](https://github.com/slim-template/slim-rails) or [Liquid](https://github.com/chamnap/liquid-rails) can be used instead of ERB. You will need to add it as a dependency in your Rails application or gem.

## Views

It is not recommended to overwrite view files. Views are build generic enough to be able to be used for all themes. If you do need to overwrite a view, they can be overwritten by adding a file in `app/themes/[THEME_NAME]/views/`.

To overwrite the frontend view for pages, create the file `app/themes/[THEME_NAME]/views/archangel/frontend/pages/show.html.erb`. Add your changed into this file.

Views use the ERB template engine. [HAML](https://github.com/indirect/haml-rails), [Slim](https://github.com/slim-template/slim-rails) or [Liquid](https://github.com/chamnap/liquid-rails) can be used instead of ERB. You will need to add it as a dependency in your Rails application or gem.

## Javascript

Theme Javascripts are found in `app/themes/[THEME_NAME]/assets/javascripts/[THEME_NAME]/`.

There are three Javascript files that are _required_ for each theme; `admin.js`, `auth.js` and `frontend.js`

Javascripts are formatted just like any other Javascript in the Rails Asset Pipeline.

Theme Javascripts can be loaded using the path

```
//= require [THEME_NAME]/admin/foo
//= require [THEME_NAME]/auth/foo
//= require [THEME_NAME]/frontend/foo
```

Though not a requirement, third party gems have the ability to apply scripts for the site. Third party Javascripts are added to the section Javascripts in the `vendor/` directory and added to your theme

```
//= require archangel/admin
//= require archangel/auth
//= require archangel/frontend
```

### Libraries

Various third party libraries are available for your theme

```
//= require jquery2
//= require jquery_ujs
//= require bootstrap
//= require moment
//= require bootstrap-datetimepicker
//= require cocoon
//= require hamburgers/hamburgers
//= require local_time
//= require select2-full
//= require trumbowyg/trumbowyg
//= require trumbowyg/plugins/base64/trumbowyg.base64
//= require trumbowyg/plugins/noembed/trumbowyg.noembed
//= require trumbowyg/plugins/preformatted/trumbowyg.preformatted
//= require trumbowyg/plugins/upload/trumbowyg.upload
```

Archangel also has helper libraries available

```
//= require archangel/object
//= require archangel/objects/translations/datetimepicker
//= require archangel/objects/routes/admin
```

## CSS/SCSS

Theme stylesheets are found in `app/themes/[THEME_NAME]/assets/stylesheets/[THEME_NAME]/`.

There are three stylesheet files that are _required_ for each theme; `admin.css`, `auth.css` and `frontend.css`

Stylesheets are formatted just like any other stylesheet in the Rails Asset Pipeline.

Theme stylesheets can be loaded using the path

```
 *= require [THEME_NAME]/admin/foo
 *= require [THEME_NAME]/auth/foo
 *= require [THEME_NAME]/frontend/foo
```

Though not a requirement, third party gems have the ability to apply styles for the site. Third party stylesheets are added to the section stylesheet in the `vendor/` directory and added to your theme

```
 *= require archangel/admin
 *= require archangel/auth
 *= require archangel/frontend
```

### Libraries

Various third party libraries are available for your theme

```
 *= require bootstrap-datetimepicker
 *= require hamburgers/hamburgers
 *= require select2
 *= require select2-bootstrap
 *= require trumbowyg/trumbowyg
```

### Bootstrap

Bootstrap is used in the default theme and available to all all other themes.

Bootstrap can be added to your theme using

```
@import 'bootstrap-sprockets';
@import 'bootstrap';
```

## Images

Theme images are found in `app/themes/[THEME_NAME]/assets/images/[THEME_NAME]/`.

Images can then be loaded into views using Rails helpers

```
<%= image_tag("[THEME_NAME]/foo.jpg") %>
```

## Translations

Theme translations are found in `app/themes/[THEME_NAME]/config/locales/`. All Archangel translations are collected under the `archangel` node. From there, translations are managed just like any other translation in Rails.

```
en:
  archangel:
    foo: bar
    hello: World
```

Translations are only loaded when the theme is selected. Only translations that need to be changed need to be added to this file. All other translations will fall back to the default translations in the Archangel gem.

Though not a requirement, it is a good idea to organize all translation nodes in alphabetical order.