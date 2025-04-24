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

# Settings and Project Settings


Extensions can define configurable settings that users can view and edit through the app's UI. These settings can be accessed in your extension code using custom React hooks, and validated using `papi.settings.registerValidator()`.

This section covers:
- How to define settings in `settings.json` and `projectSettings.json`
- How to access settings in the frontend via `useSetting` and `useProjectSetting`
- How to register validators

## Defining Settings
Settings can be stored in two places depending on their scope:
- `settings.json` – for global/user-level settings
- `projectSettings.json` – for project-scoped settings

Both files use the same structure: an array of settings groups. Each group includes a label and a set of properties, where each property defines a single setting.

Example: `settings.json`
```json
[
  {
    "label": "%settings_hello_world_group1_label%", // Group label, usually localized
    "properties": {
      "helloWorld.personName": {
        "label": "%settings_hello_world_personName_label%", // Setting label
        "default": "Bill" // Default value shown if user has not customized
      }
    }
  }
]
```
- Each setting is defined under a unique key (e.g. helloWorld.personName)
- Use localized strings for labels and descriptions (%...%)
- Default is the default value to use when the setting has not been changed.

Example: `projectSettings.json`
```json
[
  {
    "label": "%project_settings_helloWorld_group1_label%",
    "properties": {
      "helloWorld.headerSize": {
        "label": "%project_settings_helloWorld_headerSize_label%",
        "description": "%project_settings_helloWorld_headerSize_description%",
        "default": 15,
        "includeProjectInterfaces": ["^helloWorld$"],
        "excludeProjectInterfaces": [],
        "includePdpFactoryIds": [],
        "excludePdpFactoryIds": [],
      },
      "helloWorld.headerColor": {
        "label": "%project_settings_helloWorld_headerColor_label%",
        "description": "%project_settings_helloWorld_headerColor_description%",
        "default": "Black",
        "includeProjectInterfaces": ["^helloWorld$"],
        "excludeProjectInterfaces": [],
        "includePdpFactoryIds": [],
        "excludePdpFactoryIds": [],
      }
    }
  }
]
```
Differences between general settings and project settings contributions are that project settings contain:
- Optional `includeProjectInterfaces` and `excludeProjectInterfaces` to include or exclude specific project interfaces that this setting applies to.
- Optional `includePdpFactoryIds` and `excludePdpFactoryIds` to include or exclude specific project factories that this setting applies to.

## Accessing Settings in Code
To use settings inside your extension frontend, use the appropriate custom hook:
- `useSetting` for `settings.json` (General and user settings)
- `useProjectSetting` for `projectSettings.json` (Project settings)

These hooks return a tuple value of `[value, setter, resetter]`. 

Example: `useSetting`
```typescript
const [name, setName, resetName] = useSetting('helloWorld.personName', 'Kathy');
// `name` will be the saved value (or 'Kathy' as fallback if unset)
// `setName` can be used to update the setting
// `resetName` can be used to restore the setting to its default
```

Example: `useProjectSetting`
```typescript
const [headerSizePossiblyError, setHeaderSize, resetHeaderSize] = useProjectSetting(
    projectDataProviderSource,
    'helloWorld.headerSize',
    HEADER_SIZE_DEFAULT,
  );
```
- The difference between the two hooks is that with `useProjectSetting` you need to pass a `projectId` to get or set the setting for.

## Validators
You can attach custom validators to any setting using `papi.settings.registerValidator()`. This helps ensure that user input meets your extension's requirements.

Example: Registering a Validator
```typescript
const helloWorldPersonNamePromise = papi.settings.registerValidator(
  'helloWorld.personName', // Key of the setting being validated
  (value) => {
    // Return a string message if invalid, or undefined/null if valid
    if (typeof value !== 'string' || value.trim() === '') {
      return '%settings_hello_world_personName_required%'; // Localized error message
    }
    return undefined;
  }
);
```
- Validators run automatically when settings are edited
- Return a string to signal a validation error (typically a localized key)
- Return `undefined` or `null` if the value is valid
- You can await this promise in your extensions `context.registrations` at the end of the `activate` function

> [!NOTE]  
> Validation errors will be surfaced to the user in the settings UI.

# Localized Strings

In order to add localizations, you will need to create a localizedStrings.json file inside of your contributions folder. The Word List extension has a good example of a [localizedStrings.json](https://github.com/paranext/paratext-bible-extensions/blob/main/src/paratext-bible-word-list/contributions/localizedStrings.json) file. To understand more about the json structure you can look at the [localized strings model](https://github.com/paranext/paranext-core/blob/main/lib/platform-bible-utils/src/localized-strings.model.ts#L113). Basically, the localizations are grouped by language in objects that are named by their BCP 47 two letter code. That language object then holds key value pairs where the key is the localizedStringKey and the value is the translation in the language specified in the language object name. The guidelines for creating keys for localized strings is described in the [code style guide](https://github.com/paranext/paranext/wiki/Code-Style-Guide#localized-strings-guidelines).
