# Flynt for Helix

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Helix](https://helix-editor.com).

![Flynt light and dark](assets/screenshot.png)

## Install

1. Copy the theme files into `~/.config/helix/themes/` (create it if it doesn't exist):

   ```sh
   mkdir -p ~/.config/helix/themes
   cp themes/flynt_dark.toml ~/.config/helix/themes/
   cp themes/flynt_light.toml ~/.config/helix/themes/
   ```

2. Set the theme in `~/.config/helix/config.toml`:

   ```toml
   theme = "flynt_dark"
   ```

   Or switch live inside Helix with `:theme flynt_dark` / `:theme flynt_light`.

## Building from source

Themes are generated from [`theme.toml.tmpl`](theme.toml.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.toml.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
