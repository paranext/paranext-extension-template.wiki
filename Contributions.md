In this section, you will learn more about the way extensions integrate into the high-level user interface to create a user experience that feels seamless and unified and allows extensions to interact with each other in a natural and logical way.

# Files

## `/contributions` folder

The contributions folder contains JSON files with various predetermined schemas that tell Platform.Bible about various static elements that this extension contributes like menus items, settings, and localized strings. These files are optional and only need to be included if an extension actually contributes something of the relevant type. The following naming convention is suggested for consistency and human-readability, but the files can be named as desired, as they are referenced by name in manifest.json:

```
localizedStrings.json - Strings in one or more languages that will be displayed in the UI according to the language the the user has chosen to use in Platform.Bible.
menus.json - Information about menu items to be integrated into the various standard menus that appear in Platform.Bible
projectSettings.json - Information about project-specific settings that this extension stores.
settings.json - Information about the current user's application settings that this extension stores.
themes.json - Information about themes this extension provides for the application UI.
```

## `manifest.json` file

For each file in the contributions folder, there is key-value pair in the `manifest.json` file that tells Platform.Bible how to interpret that file's contents. These keys are optional and only need to be included if an extension actually contributes something of the relevant type:

```
"menus": "contributions/menus.json",
"settings": "contributions/settings.json",
"projectSettings": "contributions/projectSettings.json",
"localizedStrings": "contributions/localizedStrings.json",
"themes": "contributions/themes.json",
```

# Menus

Extensions can define menu columns, groups, and items for the application main menu and web view menus. It is important to note, columns, groups, and items can only be added to places that were marked as extensible. If you try adding something to a non-extensible location, it won't work. Menus can be defined in the `menus.json` contribution file. The Hello World extension has a good example of a [menus.json](https://github.com/paranext/paranext-core/blob/349a770d5b1c7d14c33dc213004c60003f6d71ab/extensions/src/hello-world/contributions/menus.json) file. To understand more about the JSON structure you can look at the [menus model](https://github.com/paranext/paranext-core/blob/main/lib/platform-bible-utils/src/menus.model.ts). 

There are objects for each type of menu:
- `mainMenu`: Top level menu for the application
- `webViewMenus`: Menus that apply per web view in the application
- `defaultWebViewContextMenu`: Default context menu for web views that don't specify their own
- `defaultWebViewTopMenu`: Default top menu for web views that don't specify their own

Example of a default, empty contribution:
```json
{
  "mainMenu": {
    "columns": {},
    "groups": {},
    "items": []
  },
  "defaultWebViewTopMenu": {
    "columns": {},
    "groups": {},
    "items": []
  },
  "defaultWebViewContextMenu": {
    "groups": {},
    "items": []
  },
  "webViewMenus": {}
}
```

See [How to add a column to the main menu](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-menu-column)

See [How to add a group to the main menu](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-menu-group)

See [How to add an item to the main menu](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-menu-item)

# Application Settings and Project Settings

Extensions can define configurable settings that users can view and edit through the app's UI. Application settings can be defined in the `settings.json` contribution file. Project settings can be defined in the `projectSettings.json` contribution file. These settings can be accessed in your extension code using custom React hooks, and validated using `papi.settings.registerValidator()`.

See [How to add a new application setting](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-new-application-setting)

See [How to use application settings with React](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#use-application-settings-in-react-frontend)

See [How to use applications settings non-React](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#use-application-settings-non-react)

See [How to add a new project setting](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-new-project-setting)

See [How to use project settings with React](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#use-project-settings-in-react-frontend)

# Localized Strings

In order to add localizations, you will need to create a localizedStrings.json file inside of your contributions folder. See [How to localize strings to another language in the UI](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#localize-strings-to-another-language-in-the-ui) for detailed instructions. 

The Word List extension has a good example of a [localizedStrings.json](https://github.com/paranext/paratext-bible-extensions/blob/main/src/paratext-bible-word-list/contributions/localizedStrings.json) file. To understand more about the json structure you can look at the [localized strings model](https://github.com/paranext/paranext-core/blob/main/lib/platform-bible-utils/src/localized-strings.model.ts#L113). Basically, the localizations are grouped by language in objects that are named by their BCP 47 two letter code. That language object then holds key value pairs where the key is the localizedStringKey and the value is the translation in the language specified in the language object name. The guidelines for creating keys for localized strings is described in the [code style guide](https://github.com/paranext/paranext/wiki/Code-Style-Guide#localized-strings-guidelines).

# Themes

Extensions can define themes for the application UI to use in a themes file (in the extension template, this file is `contributions/themes.json`). Themes come in families and types. A theme family is a group of themes that are associated together. A theme family has multiple themes, each with its own type. The two special types that can be toggled between are `light` and `dark` theme types, but extensions can define other types if they want.

The themes contribution file is a [`ThemeFamiliesById`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ThemeFamiliesById.html) object and is laid out as such:

```json
{
  "myThemeFamily": {
    "light": {
      "label": "%theme_label_myThemeFamily_light%",
      "cssVariables": {
        "background": "0 0% 50%"
      }
    },
    "dark": {
      "label": "%theme_label_myThemeFamily_dark%",
      "cssVariables": {
        "background": "222.2 84% 25%",
        "foreground": "210 40% 75%"
      }
    }
  },
  "myOtherThemeFamily": {
    ...
  }
}
```

You can see the [ThemeDefinition](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ThemeDefinition.html) type and [the built-in themes](https://github.com/paranext/paranext-core/blob/main/src/shared/data/themes.data.json) to get an idea of all the fields you can provide. If a `ThemeDefinition` does not contain a value for a specific field, it will be inherited from the default theme for the matching theme type. For example, the `dark` theme in the `myThemeFamily` example above does not provide a value for `secondary-foreground`, so that will be inherited from the default theme's `dark` type `secondary-foreground` value.

In Platform.Bible, [`''` is the default theme family](https://github.com/paranext/paranext-core/blob/main/src/shared/data/platform.data.ts#L11). In Paratext 10 Studio, `paratext` is the default theme family.

See [How to add a new theme (theme family or theme type)](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#add-a-new-theme-theme-family-or-theme-type)

See [How to interact with the application theme](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#interact-with-the-application-theme)