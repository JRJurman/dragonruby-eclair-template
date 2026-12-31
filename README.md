# DragonRuby Eclair Template

This example is a simple [DragonRuby](https://dragonruby.org/) program that validates the different behaviors of [eclair](https://github.com/JRJurman/eclair) in a DragonRuby game.

# Dependencies

This depends on c-extension support (available in the Indie and Pro tiers of DragonRuby).

# Instructions

1. Copy files to the `/mygame/` directory, keeping the directory structure (app, app-native).
2. Copy all the files from this project's `src` folder into `/mygame/app-native/eclair`.
3. Run the build script (`./app-native/build-macos.sh`, `./app-native/build-web.sh`, etc) from the `/mygame` directory.
4. Kick off the application / web build

# Web Export

## HTML Stubs

The default start button in the HTML stub may not be keyboard accessible on all platforms / browsers. You can make the start button accessible by adding attributes to the start button in `.dragonruby/stubs/html5/dragonruby-html5-loader.js` (around line 590):

```diff
document.body.appendChild(div);
+div.tabIndex = 0;
+div.role = "button";
div.addEventListener('click', Module.clickToPlayListener);
```

## Screen Reader Detection

Web is the one platform where we can't trivially detect if a Screen Reader is running. If you plan on exporting for web, you may want to offer switching between `:synthesizer_only` and `:screen_reader_only`. As with all platforms, it is important to test on real hardware with real screen readers.
