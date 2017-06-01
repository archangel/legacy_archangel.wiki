## Generate an Application Theme

Generate a theme to `app/themes/` of your Rails application named `foobar`. This will generate a theme into `app/themes/foobar`

```
$ bundle exec rails g archangel:theme --theme-name=foobar
```

Generate a theme to `app/themes/` of your Rails application named `foo_bar`. This will generate a theme into `app/themes/foo_bar`

```
$ bundle exec rails g archangel:theme --theme-name=foo bar
```

If you do not pass a `theme-name` flag, it will generate a theme with the name "unknown theme" into `app/themes/unknown_theme`

## Generate a Theme Gem

TODO