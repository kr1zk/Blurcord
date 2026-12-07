# Blurcord

Frosted glass for Discord's dark theme. Translucent blurred panels over your own background, rounded surfaces and soft glass shadows.

![Preview](.github/preview.png)

> [!IMPORTANT]
> - Switch Discord to the dark theme in `Settings > Appearance`. The light theme isn't styled.
> - Discord renames its classes often. If something breaks after an update, open an issue with a screenshot.

# Installation

## Vencord

#### Online
1. Go to `Settings > Vencord > Themes > Online Themes`
2. Paste `https://raw.githubusercontent.com/kr1zk/Blurcord/main/Blurcord.theme.css`

#### Local
1. Download [Blurcord.theme.css](https://raw.githubusercontent.com/kr1zk/Blurcord/main/Blurcord.theme.css)
2. Go to `Settings > Vencord > Themes > Local Themes > Open Themes Folder`
3. Drop the file in and enable **Blurcord**

## BetterDiscord

1. Download [Blurcord.theme.css](https://raw.githubusercontent.com/kr1zk/Blurcord/main/Blurcord.theme.css)
2. Go to `Settings > BetterDiscord > Themes > Open Themes Folder`
3. Drop the file in and enable **Blurcord**

## Other

Put this at the very top of your custom CSS:

```css
@import url("https://raw.githubusercontent.com/kr1zk/Blurcord/main/Blurcord.theme.css");
```

# Customization

The variables are in the `:root` block at the top of the theme. To keep your changes after updates, put them in QuickCSS (Vencord) or Custom CSS (BetterDiscord) instead.

```css
:root {
    --background-image: url("https://i.ibb.co/xxxxxxx/wallpaper.png");
    --blur-strength: 7px;
    --brightness-level: 0.8;
    --glass-radius: 20px;
    --glass-gap: 10px;
    --glass-tint: rgb(19 23 35 / 42%);
}
```

### Background

Use a direct image link. Vencord only loads images from allowed hosts, so [ImgBB](https://imgbb.com) (`i.ibb.co`) or Imgur (`i.imgur.com`) work best. Discord links (right-click the image, then **Copy Link**) also work, but they expire after about 24 hours. Set the image to `none` to use the built-in gradient.

# Credits

Made by kr1zk. Based on [Glasscord](https://github.com/NMWplays/Glasscord) by NMWplays, which is no longer maintained. Modified in 2026: selectors updated for the current Discord client and glass panels reworked.

Licensed under [AGPL-3.0-or-later](LICENSE.txt).
