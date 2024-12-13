In this section, you will learn more about the way extensions integrate into the high-level user interface to create a user experience that feels seamless and unified and allows extensions to interact with each other in a natural and logical way.

# Files

## `/contributions` folder

The contributions folder contains JSON files with various predetermined schemas that tell Platform.Bible about the menus items, settings, and localized strings that this extension contributes. These files are optional and only need to be included if an extension actually contributes something of the relevant type. The following naming convention is suggested for consistency and human-readability, but the files can be named as desired, as they are referenced by name in manifest.json:

```
localizedStrings.json - Strings in one or more languages that will be displayed in the UI according to the language the the user has chosen to use in Platform.Bible.
menus.json - Information about menu items to be integrated into the various standard menus that appear in Platform.Bible
projectSettings.json - Information about project-specific settings that this extension stores.
settings.json - Information about the current user's application settings that this extension stores.
```

## `manifest.json` file

For each file in the contributions folder, there is key-value pair in the `manifest.json` file that tells PLatform.Bible how to interpret that file's contents. These keys are optional and only need to be included if an extension actually contributes something of the relevant type:

```
"menus": "contributions/menus.json",
"settings": "contributions/settings.json",
"projectSettings": "contributions/projectSettings.json",
"localizedStrings": "contributions/localizedStrings.json",
```

# Menus

_Add details here._

# Settings

_Add details here._

# Project Settings

_Add details here._

# Localized Strings

In order to add localizations, you will need to create a localizedStrings.json file inside of your contributions folder. The Word List extension has a good example of a [localizedStrings.json](https://github.com/paranext/paratext-bible-extensions/blob/main/src/paratext-bible-word-list/contributions/localizedStrings.json) file. To understand more about the json structure you can look at the [localized strings model](https://github.com/paranext/paranext-core/blob/main/lib/platform-bible-utils/src/localized-strings.model.ts#L113). Basically, the localizations are grouped by language in objects that are named by their BCP 47 two letter code. That language object then holds key value pairs where the key is the localizedStringKey and the value is the translation in the language specified in the language object name. The guidelines for creating keys for localized strings is described in the [code style guide](https://github.com/paranext/paranext/wiki/Code-Style-Guide#localized-strings-guidelines).
