# As an extension developer, how do I ...

***

### Add a new application setting
<details>
<summary><i>Click here for details</i></summary>

1. Locate the settings contribution file for your extension. This is identified by the [`settings` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`settings.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).

2. Add an object into the array for each setting that you want to add. Here is the general format to use:

    ```json
    {
      "label": "%localizeKey_for_settings_group_name_to_display_in_settings_ui%",
      "description": "%localizeKey_for_settings_group_description_to_display_in_settings_ui%",
      "properties": {
        "<my extension name>.<my setting name>": {
          "label": "%localizeKey_for_setting_name_to_display_in_settings_ui%",
          "description": "%localizeKey_for_setting_description_to_display_in_settings_ui%",
          "default": <default value for this setting>,
          "derivesFrom": <optional name of other setting that will be used as the starting value of this setting the first time it is loaded>
        }
      }
    }
    ```

    For example, the following could be the data for a setting called "colorScheme" in an extension named "myExtension":
    ```json
    {
      "label": "%myExtension_setting_group_name%",
      "description": "%myExtension_setting_group_description%",
      "properties": {
        "myExtension.colorScheme": {
          "label": "%myExtension_setting_color_scheme%",
          "description": "%myExtension_setting_color_scheme_user_description%",
          "default": "standard"
        }
      }
    }
    ```

3. Provide localization values for all of the [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html) values in the labels and descriptions from your `settings.json` file. See [the How To about localizing strings](#localize-strings-to-another-language-in-the-application-ui) for more information. You should provide localization values for English (`en`) in addition to any other languages you are targeting.

4. In your extension's `d.ts` file, declare all of the settings you defined in step 2.

    ```ts
    export interface SettingTypes {
      /** Color scheme used by myExtension */
      'myExtension.colorScheme': string;
    }
    ```

5. In your extension's [`activate()`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#extension-activate-function) function, [add a validator for each setting](https://paranext.github.io/paranext-core/papi-dts/interfaces/shared_services_project-settings.service-model.IProjectSettingsService.html#registervalidator) to determine whether a new value is valid. Also, add the validator to `context.registrations` so it will be removed if your extension is deactivated.

    ```ts
    const colorSchemeValidationPromise = papi.settings.registerValidator(
      'myExtension.colorScheme',
      async (newValue) => typeof newValue === 'string' && (newValue as string).length > 0,
    );

    context.registrations.add(await colorSchemeValidationPromise);
    ```

**NOTE: Settings apply to your extension regardless of what project a user has open. If you want a different value to be configurable on a per project basis, use a [project setting](#add-a-new-project-setting) instead.**

</details>

***

### Use application settings in React frontend
<details>
<summary><i>Click here for details</i></summary>

1. In your `web-view.tsx` file, import the `useSetting` hook from the PAPI.

    ```ts
    import { useSetting } from '@papi/frontend/react'
    ```

2. Call the hook with the setting key of the setting you want to retrieve or set and a default value. If the default value is not a `boolean`, `integer`, or `string` it should be wrapped in a `useMemo` to be made stable. The hook returns `[setting, setSetting, resetSetting, isLoading]`. 
    - `setting` is the current state of the setting, either `defaultState`, the stored value, or a `PlatformError` if loading the value fails. See [Determine if a value is of type PlatformError](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#determine-if-a-value-is-of-type-platformerror)
    - `setSetting` is a function that updates the setting to a new value.
    - `resetSetting` is a function that removes the setting and resets the value to `defaultState` from the settings contribution.
    - `isLoading` is a boolean that tells you if the value of the setting is still loading, so you can wait for the setting to load and create responsive UI's.


    ```ts
    const [setting, setSetting, resetSetting, isLoading] = useSetting(
        'helloWorld.personName',
        'Kathy',
    );
    ```

Now you can use and manipulate the application setting with `setting`, `setSetting`, and `resetSetting`.

</details>

***

### Use application settings (non-React)
<details>
<summary><i>Click here for details</i></summary>

We can use and change application settings throughout the platform with the following functions, and a setting key, which is the string id of the setting for which the value is being get, set, or subscribed to.

1. Import the papi object.
    - In HTML web-view:
    ```ts
    const papi = require('@papi/frontend');
    ```

    - In backend: 
    ```ts
    import { papi } from '@papi/backend';
    ```

2. To get a setting value, call `papi.settings.get` with the relevant setting key. This function returns the value of the specified setting, parsed to an object. Returns default setting if setting does not exist.
    ```ts
       const settingValue = await papi.settings.get('helloWorld.personName');
    ```

3. To set a setting value, call `papi.settings.set` with the relevant setting key, and the value you would like to set it to. This function returns information that the PAPI uses to interpret whether to send out updates. Defaults to `true` (meaning send updates only for this data type). 

    ```ts
       const updateInstructions = await papi.settings.set('helloWorld.personName', 'Ben');
    ```

4. To reset a setting to its default value, call `papi.settings.reset` with the relevant setting key. This function returns `true` if successfully reset the project setting. `false` otherwise.

    ```ts
       const isResetSuccessful = await papi.settings.reset('helloWorld.personName');
    ```

5. To subscribe to a setting, call `papi.settings.subscribe`. You need to pass it the setting key, a callback function that will be called whenever the specified setting is updated, and optional subscriber options that adjust how the subscriber emits updates. If there is an error while retrieving the updated data, the callback will run with a `PlatformError` instead of the data. See [Determine if a value is of type PlatformError](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#determine-if-a-value-is-of-type-platformerror). This function returns an `Unsubscriber` that should be called whenever the subscription should be deleted.

    ```ts
       let name;
       const unsubscriber = await papi.settings.subscribe(
          'helloWorld.personName', 
          (newValue: string | PlatformError) => { 
             if (!isPlatformError(newValue)) name = newValue;
          },
          { retrieveDataImmediately: false, whichUpdates: '*' }
       )
    ```

</details>

***

### Add a new project setting
<details>
<summary><i>Click here for details</i></summary>

1. Locate the project settings contribution file for your extension. This is identified by the [`projectSettings` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`projectSettings.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).

2. Add an object into the array for each project setting that you want to add. Here is the general format to use:

    ```json
    {
      "label": "%localizeKey_for_project_settings_group_name_to_display_in_settings_ui%",
      "description": "%localizeKey_for_project_settings_group_description_to_display_in_settings_ui%",
      "properties": {
        "<my extension name>.<my setting name>": {
          "label": "%localizeKey_for_project_setting_name_to_display_in_settings_ui%",
          "description": "%localizeKey_for_project_setting_description_to_display_in_settings_ui%",
          "default": <default value for this setting>,
          "includeProjectInterfaces": <optional regular expressions identifying which projects this setting applies to>,
          "excludeProjectInterfaces": <optional regular expressions identifying which projects this setting does not apply to>,
          "includePdpFactoryIds": <optional regular expressions identifying which projects this setting applies to>,
          "excludePdpFactoryIds": <optional regular expressions identifying which projects this setting does not apply to>
        }
      }
    }
    ```

    For example, the following could be the data for a project setting called "specialFeatureEnabled" in an extension named "myExtension":
    ```json
    {
      "label": "%myExtension_project_setting_group_name%",
      "description": "%myExtension_project_setting_group_description%",
      "properties": {
        "myExtension.specialFeatureEnabled": {
          "label": "%myExtension_project_setting_special_feature%",
          "description": "%myExtension_project_setting_special_feature_user_description%",
          "default": false,
          "includeProjectInterfaces": ["Scripture"]
        }
      }
    }
    ```

    If you want to limit your extension to working with `Scripture` projects, you will want to specify that as a value for `includeProjectInterfaces`. If you don't want to limit your extension to particular types of projects, then you don't need to specify a value. Using `includePdpFactoryIds`, `excludePdpFactoryIds`, and `excludeProjectInterfaces` values is advanced and not necessary in most cases.

    Here is more information about:
    - [`includeProjectInterfaces`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ModifierProject.html#includeprojectinterfaces)
    - [`excludeProjectInterfaces`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ModifierProject.html#excludeprojectinterfaces)
    - [`includePdpFactoryIds`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ModifierProject.html#includepdpfactoryids)
    - [`excludePdpFactoryIds`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ModifierProject.html#excludepdpfactoryids)

    If you are working with [custom project types you created](https://paranext.github.io/paranext-core/papi-dts/interfaces/papi-shared-types.ProjectDataProviderInterfaces.html), then you will need to understand project interfaces in more detail.
 
3. Provide localization values for all of the [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html) values in the labels and descriptions from your `projectSettings.json` file. See [the How To about localizing strings](#localize-strings-to-another-language-in-the-application-ui) for more information. You should provide localization values for English (`en`) in addition to any other languages you are targeting.

4. In your extension's `d.ts` file, declare all of the settings you defined in step 2.

    ```ts
    export interface ProjectSettingTypes {
      /** Determines whether "special feature" is enabled within myExtension */
      'myExtension.specialFeatureEnabled': boolean;
    }
    ```

5. In your extension's [`activate()`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#extension-activate-function) function, [add a validator for each project setting](https://paranext.github.io/paranext-core/papi-dts/interfaces/shared_services_project-settings.service-model.IProjectSettingsService.html#registervalidator) to determine whether a new value is valid. Also, add the validator to `context.registrations` so it will be removed if your extension is deactivated.

    ```ts
    const specialFeaturePromise = papi.projectSettings.registerValidator(
      'myExtension.specialFeatureEnabled',
      async (newValue) => typeof newValue === 'boolean',
    );

    context.registrations.add(await specialFeaturePromise);
    ```

</details>

***

### Use project settings in React frontend
<details>
<summary><i>Click here for details</i></summary>

1. In your `web-view.tsx` file, import the `useProjectSetting` hook from the PAPI.

    ```ts
    import { useProjectSetting } from '@papi/frontend/react'
    ```

2. Call the hook with the project data provider source of the project (relevant `projectId`), the setting key of the setting you want to retrieve or set, and a default value. If the default value is not a `boolean`, `integer`, or `string` it should be wrapped in a `useMemo` to be made stable. The hook returns `[setting, setSetting, resetSetting, isLoading]`. 
    - `setting` is the current state of the setting, either `defaultState`, the stored value, or a `PlatformError` if loading the value fails. See [Determine if a value is of type PlatformError](https://github.com/paranext/paranext-extension-template/wiki/Extension-Development-'How-To'-Guide#determine-if-a-value-is-of-type-platformerror).
    - `setSetting` is a function that updates the setting to a new value.
    - `resetSetting` is a function that removes the setting and resets the value to `defaultState` from the settings contribution.
    - `isLoading` is a boolean that tells you if the value of the setting is still loading, so you can wait for the setting to load and create responsive UI's.


    ```ts
    const [setting, setSetting, resetSetting, isLoading] = useProjectSetting(
        projectId,
        'helloWorld.headerColor',
        'Red',
    );
    ```

Now you can use and manipulate the project setting with `setting`, `setSetting`, and `resetSetting`.

</details>

***

### Add a menu column
<details>
<summary><i>Click here for details</i></summary>

Menu columns define vertical sections in a menu where groups and items are organized. Columns are most commonly used in the main application menu and WebView top menus.

You can define columns in the following places in your `menus.json` contribution file:

- `mainMenu.columns`
- `defaultWebViewTopMenu`
- `webViewMenus["webViewId"].topMenu.columns`

Steps to add a menu column:

1. Locate the menu contribution file for your extension. This is identified by the [`menus` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`menus.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).
2. Locate or add the `columns` object under the appropriate menu.
3. Add a new key-value pair where the key is the column ID and the value is an object containing:
   - `label`: Localize key that represents the text of this menu item to display
   - `order`: Relative numerical order of this item compared to other columns.

Example:

```json
{
  "mainMenu": {
    "columns": {
      "helloWorld.column": {
        "label": "%mainMenu_column_helloWorld%",
        "order": 3
      }
    },
    "groups": {},
    "items": []
  },
  "defaultWebViewTopMenu": {},
  "defaultWebViewContextMenu": {},
  "webViewMenus": {
    "helloWorld.helloWorld": {
      "includeDefaults": true,
      "topMenu": {
        "columns": {
          "helloWorld.column": {
            "label": "%mainMenu_column_helloWorld%",
            "order": 3
          }
        },
        "groups": {},
        "items": []
      },
      "contextMenu": {
        "groups": {},
        "items": []
      }
    }
  }
}
```

You can now reference `helloWorld.column` when defining groups to control which column they appear in.

</details>

***

### Add a menu group
<details>
<summary><i>Click here for details</i></summary>

Menu groups are used to organize related menu items together within a column or context menu. They help you structure the menu visually and logically, especially when multiple actions belong to the same category. Groups can be added to a column or a submenu.

Groups can be added under these menu scopes:

- `mainMenu.groups`
- `defaultWebViewMenuTopMenu.groups`
- `defaultWebViewContextMenu.groups`
- `webViewMenus["webViewId"].topMenu.groups`
- `webViewMenus["webViewId"].contextMenu.groups`

Steps to add a menu group:

1. Locate the menu contribution file for your extension. This is identified by the [`menus` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`menus.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).
2. Locate or create the `groups` object in the relevant menu section.
3. Add a new key-value pair where the key is the group ID and the value is an object containing:
   - `column` or `menuItem`: ID of the column or submenu item to add this group to
   - `isExtensible`: Optional boolean that determines whether other items can be added to this after is has been defined
   - `order`: Relative numerical order of this item compared to other groups in the same parent/scope

Example:

```json
{
  "mainMenu": {
    "columns": {},
    "groups": {
      "helloWorld.helloWorldProjects": {
        "order": 1.5,
        "isExtensible": true,
        "menuItem": "helloWorld.projectSubmenu"
      }
    },
    "items": []
  },
  "defaultWebViewTopMenu": {
    "columns": {},
    "groups": {
      "helloWorld.helloWorldProjects": {
        "order": 1.5,
        "isExtensible": true,
        "column": "helloWorld.column"
      }
    },
    "items": []
  },
  "defaultWebViewContextMenu": {
    "groups": {
      "helloWorld.helloWorldProjects": {
        "order": 1.5,
        "isExtensible": true,
        "column": "helloWorld.column"
      }
    },
    "items": []
  },
  "webViewMenus": {
    "helloWorld.helloWorld": {
      "includeDefaults": true,
      "topMenu": {
        "columns": {},
        "groups": {
          "helloWorld.helloWorldProjects": {
            "order": 1.5,
            "isExtensible": true,
            "column": "helloWorld.column"
          }
        },
        "items": []
      },
      "contextMenu": {
        "groups": {
          "helloWorld.helloWorldProjects": {
            "order": 1.5,
            "isExtensible": true,
            "column": "helloWorld.column"
          }
        },
        "items": []
      }
    }
  }
}
```

</details>

***

### Add a menu item
<details>
<summary><i>Click here for details</i></summary>

Menu items define the actual clickable entries that users see and interact with. Each item is placed inside a group (and optionally, a column), and triggers a command or built-in behavior. Menu items can contain a command to run when the item is clicked OR host a submenu.

You can add menu items in any of the following:
- `mainMenu.items`
- `defaultWebViewTopMenu.items`
- `defaultWebViewContextMenu.items`
- `webViewMenus["webViewId"].topMenu.items`
- `webViewMenus["webViewId"].contextMenu.items`

Steps to add a menu item:
1. Locate the menu contribution file for your extension. This is identified by the [`menus` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`menus.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).
2. Locate or add the `items` array under the appropriate menu.
3. Add a new menu item object containing:
  - `order`: Relative numerical order of this item compared to other menu items in the same parent
  - `group`: ID of the menu group to add this item to
  - `label`: Localize key that represents the text of this menu item to display
  - `searchTerms`: Optional localize key that represents words the platform should reference when users are searching for menu items
  - `tooltip`: Optional localize key that represents text to display if a mouse pointer hovers over the menu item
  - `localizeNotes`: Additional information provided by developers to help people who perform localization

  IF this menu item contains a submenu, your item object needs to contain:
  - `id`: ID for this menu item that holds a submenu, so that it can be referenced
 
  IF this menu item contains a command, your item object needs to contain:
  - `command`: The name of the PAPI command to run when the item is selected
  - `iconPathAfter`: Optional string uri path to an icon to display after the item text
  - `iconPathBefore`: Optional string uri path to an icon to display before the item text

Example:
```json
{
  "mainMenu": {
    "columns": {
      "helloWorld.column": {
        "label": "%helloWorld.mainMenuColumn%",
        "order": 3
      }
    },
    "groups": {
      "helloWorld.group": {
        "order": 1,
        "column": "helloWorld.column"
      }
    },
    "items": [
      {
        "order": 1,
        "group": "helloWorld.group",
        "label": "%helloWorld.mainMenuItem%",
        "command": "helloWorld.helloWorld",
        "tooltip": "%helloWorld.mainMenuItemTooltip%",
        "localizeNotes": "Main menu item that triggers the helloWorld command"
      }
    ]
  },
  "defaultWebViewTopMenu": {
    "columns": {},
    "groups": {
      "helloWorld.group": {
        "order": 1,
        "column": "helloWorld.column"
      }
    },
    "items": [
      {
        "order": 1,
        "group": "helloWorld.group",
        "label": "%helloWorld.topMenuItem%",
        "command": "helloWorld.helloWorld",
        "tooltip": "%helloWorld.topMenuItemTooltip%",
        "localizeNotes": "Top menu item in default WebView that triggers the helloWorld command"
      }
    ]
  },
  "defaultWebViewContextMenu": {
    "groups": {
      "helloWorld.group": {
        "order": 1,
        "column": "helloWorld.column"
      }
    },
    "items": [
      {
        "order": 1,
        "group": "helloWorld.group",
        "label": "%helloWorld.contextMenuItem%",
        "command": "helloWorld.helloWorld",
        "tooltip": "%helloWorld.contextMenuItemTooltip%",
        "localizeNotes": "Context menu item in default WebView that triggers the helloWorld command"
      }
    ]
  },
  "webViewMenus": {
    "helloWorld.helloWorld": {
      "includeDefaults": true,
      "topMenu": {
        "columns": {},
        "groups": {
          "helloWorld.group": {
            "order": 1,
            "column": "helloWorld.column"
          }
        },
        "items": [
          {
            "order": 2,
            "group": "helloWorld.group",
            "label": "%helloWorld.webViewTopMenuItem%",
            "command": "helloWorld.helloWorld",
            "tooltip": "%helloWorld.webViewTopMenuItemTooltip%",
            "localizeNotes": "Top menu item in helloWorld WebView that triggers the helloWorld command"
          }
        ]
      },
      "contextMenu": {
        "groups": {
          "helloWorld.group": {
            "order": 1,
            "column": "helloWorld.column"
          }
        },
        "items": [
          {
            "order": 2,
            "group": "helloWorld.group",
            "label": "%helloWorld.webViewContextMenuItem%",
            "command": "helloWorld.helloWorld",
            "tooltip": "%helloWorld.webViewContextMenuItemTooltip%",
            "localizeNotes": "Context menu item in helloWorld WebView that triggers the helloWorld command"
          }
        ]
      }
    }
  }
}
```

</details>

***

### Set a React WebView property via a menu command
<details>
<summary><i>Click here for details</i></summary>

You can create a menu command that lets an extension control a WebView property (for example, toggling a panel’s visibility). This is done by:

1. [Adding a menu item](#add-a-menu-item) to invoke the command from a WebView menu.
2. Defining a message that can be sent to the WebView.
3. Defining and implementing a function on the controller to post the message to the intended WebView using `postMessageToWebView`.
4. Writing a handler function that interacts with the WebView controller.
5. Registering that handler function as a command via the PAPI.
6. Listening for messages in the WebView to update its state as necessary.

#### Example: Toggle a property in a WebView

This example assumes [a menu item has already been added](#add-a-menu-item) to a menu for the `someExtensionView.react` WebView and has `someExtensionView.toggleSomeProperty` as its `command`.

##### Define internal types, including the WebView Controller
In the extension's type declaration file, define the types for sending messages to the WebView, and define the WebView controller type with a  function declaration that can be called from the command handler:

```typescript
// src\types\someExtension.d.ts
declare module 'some-extension-view' {
  import type { NetworkableObject } from '@papi/core';
  ...
  
  export type SomeViewMessageToggleSomeProperty = {
    method: 'toggleSomeProperty';
  };

  /** Message(s) sent to the web view */
  export type SomeWebViewMessage =
    | SomeViewMessageToggleSomeProperty;

  ...

  /** Options for configuring the WebView when opening it (needed if the toggle state is to be persisted) */
  export type OpenSomeViewOptions = {
    /** Flag indicating whether some property is set */
    someBooleanProperty?: boolean;
  };

  export type SomeWebViewController = NetworkableObject<{
    /** Toggle some property */
    toggleSomeProperty(): Promise<void>;
  }>;
}
```

##### Define types to be shared publicly via the PAPI

In the extension's type declaration file, extend the `CommandHandlers` interface to include the command that will be registered with PAPI:

```typescript
// src\types\someExtension.d.ts
declare module 'papi-shared-types' {
  import type {
    OpenSomeViewOptions, // if used in command(s) to open the WebView (not shown in this example)
    SomeWebViewController,
  } from 'some-extension-view';

  export interface CommandHandlers {
    /**
     * Toggles some property for the given the WebView ID
     *
     * @param webViewId The WebView ID of the view in which the menu item for this command was selected.
     */
    'someExtensionView.toggleSomeProperty': (webViewId: string | undefined ) => Promise<void>;
  }

  export interface WebViewControllers {
    'someExtensionView.react': SomeWebViewController;
  }
}
```

##### Implement the command-handler function

Define the function to handle the menu command (`someExtensionView.toggleSomeProperty`). Since the menu item associated with that command was added to a WebView menu, PAPI automatically provides the ID of the WebView when it calls the command. This function can either be defined directly in `main.ts` or imported into it to be used during activation as a parameter to `registerCommand`:

```typescript
// src\main.ts
...
const someWebViewType = 'someExtensionView.react';
...

async function toggleSomeWebViewProperty(webViewId: string | undefined): Promise<void> {
  if (!webViewId) return;

  const webViewDef = await papi.webViews.getOpenWebViewDefinition(webViewId);
  if (!webViewDef) return;

  if (webViewDef.webViewType !== someWebViewType) return;

  const controller = await papi.webViews.getWebViewController(someWebViewType, webViewId);
  if (!controller) return;

  await controller.toggleSomeProperty();
}
```

##### Define the controller function

Define the WebView controller function declared previously (`toggleSomeProperty`) and return it as part of the `SomeWebViewController` object created in an override of `createWebViewController` in the `WebViewFactory`. This function is able to post a message to the correct WebView using:
1. the ID of the currentWebViewDefinition (which the controller tracks by subscribing to `onDidUpdateWebView`)
2. The webViewNonce that was passed into `createWebViewController`

```typescript
// src\main.ts
...
import {
  SomeWebViewMessage,
  SomeWebViewController,
} from 'some-extension-view';
...

class SomeWebViewFactory extends WebViewFactory<typeof someWebViewType> {

  ...

  override async createWebViewController(
    webViewDefinition: WebViewDefinition,
    webViewNonce: string,
  ): Promise<SomeWebViewController> {
    let currentWebViewDefinition: SavedWebViewDefinition = webViewDefinition;
    const unsubFromWebViewUpdates = papi.webViews.onDidUpdateWebView(({ webView }) => {
      if (webView.id === currentWebViewDefinition.id) currentWebViewDefinition = webView;
    });
    return {
      async toggleSomeProperty() {
        try {
          const message: SomeWebViewMessage = { method: 'toggleSomeProperty', };
          await papi.webViewProviders.postMessageToWebView(
            currentWebViewDefinition.id,
            webViewNonce,
            message,
          );
        } catch (e) {
          const message = `Some WebView Controller ${currentWebViewDefinition.id} threw while running toggleSomeProperty! ${getErrorMessage(e)}`;
          logger.warn(message);
          throw new Error(message);
        }
      },
      async dispose() {
        return unsubFromWebViewUpdates();
      },
    };
  }
} 
```

#### Register the command

In the `activate` function in the extension's `main.ts` file, call `registerCommand` so that PAPI will call the handler function (`toggleSomeWebViewProperty`) when the user selects the menu item in the WebView menu:

```typescript
// src\main.ts

const togglePropertyCommandPromise = papi.commands.registerCommand(
  'someExtensionView.toggleSomeProperty',
  toggleSomeWebViewProperty,
  {
    method: {
      summary: 'Toggle a property in a WebView',
      params: [
        {
          name: 'webViewId',
          required: false,
          summary: 'The ID of the WebView to update',
          schema: { type: 'string' },
        },
      ],
      result: {
        name: 'return value',
        schema: { type: 'null' },
      },
    },
  },
);

// Store the unsubscriber to remove the command later
context.registrations.add(await togglePropertyCommandPromise);
```

#### Listen for WebView messages

Finally, in the WebView component, you can listen for messages from the WebView controller to update the UI state:

```typescript
// src\some.web-view.tsx
...
import type { WebViewProps } from '@papi/core';
...

globalThis.webViewComponent = function SomeWebView({
  id: webViewId,
  useWebViewState,
}: WebViewProps) {

  const [someProperty, setSomeProperty] = useWebViewState<boolean>(
    'someBooleanProperty',
    false,
  );

  const somePropertyRef = useRef(someProperty);
  useEffect(() => {
    somePropertyRef.current = someProperty;
  }, [someProperty]);

  useEffect(() => {
    const listener = ({ data: message }: MessageEvent<SomeWebViewMessage>) => {
      switch (message.method) {
        case 'toggleSomeProperty':
          const { current } = somePropertyRef;
          setSomeProperty(!current);
          break;
        default:
          logger.debug(`Unknown message method: ${message.method}`);
          break;
      }
    }

    window.addEventListener('message', listener);
    return () => {
      window.removeEventListener('message', listener);
    };
  }, [setSomeProperty]);

...
```
</details>

***

### Localize strings to another language in the UI
<details>
<summary><i>Click here for details</i></summary>

1. Select the target locale for localizing values. The locale will need to be identified as a [BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag). Normally a 2 letter language code (e.g., `pt` for Portuguese) would be a good choice. However, if you are trying to localize for a particular language variant that could meaningfully different between members of the same language community, you might want to be more specific (e.g., `pt-BR` for Brazilian Portuguese).

2. Identify the [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html) values that you want to localize. These will all be of the form `%_____%`. That is, they all start and end with a percentage sign (`%`). If you are adding UI in your extension, the values will be used in your code. If you want to see all `LocalizeKey` values currently loaded by the application and their associated localized strings, do the following:
    - Select `Help` > `Open Developer Documentation` in the application menu. A web browser should open to "Live PAPI documentation".
    - Click on the `INSPECTOR` to open a pane at the bottom of the browser.
    - Paste the following in the box on left side:
      ```js
      {
        "jsonrpc": "2.0",
        "method": "object:platform.localizationDataServiceDataProvider-data.retrieveCurrentLocalizedStringData",
        "params": [],
        "id": 1000
      }
      ```
    - Click the "Play" button immediately above the box where you pasted the JSON value in the previous step.
    - Copy value of `result` in the returned payload.

3. Locate the localized string contribution file for your extension. This is identified by the [`localizedStrings` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is `localizedStrings.json` in your `contributions` folder.

4. Create a section in the `localizedStrings` file for your selected locale. Enter the localized values. For example:

    ```json
    {
      "metadata": {},
      "localizedStrings": {
        "fr": {
          "%general_open%": "Ouvrir",
        }
      }
    }
    ```

**NOTE: Localized strings are all part of a global namespace in the application. If you provide a localization value for a given [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html), that localization value will be used everywhere in the application that uses the same [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html). It doesn't matter what code (e.g., the core platform, your extension, a different extension, etc.) is displaying the string.**
</details>

***

### Add a new type of data
<details>
<summary><i>Click here for details</i></summary>

If you want extensions (yours and others) to be able to call [`useData`](https://paranext.github.io/paranext-core/papi-dts/functions/renderer_hooks_papi-hooks_use-data.hook.useData.html) to read/write data that your extension controls, you need to create a [`DataProvider`](https://paranext.github.io/paranext-core/papi-dts/interfaces/papi-shared-types.DataProviders.html) and register it with the application when it starts up.

Here is an example of how you could do this for a service in an extension named `myExtension` that defines a data type called `Footnote` that is an array of strings tied to a [`ScriptureReference`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ScriptureReference.html).

1. In your extension's `d.ts` file, create a type that defines the named data types you want to expose.

    ```ts
    /**
     * Data types for reading and writing custom footnote data
     */
    export type FootnoteProviderDataTypes = {
      Footnotes: DataProviderDataType<ScriptureReference, string[], string[]>;
    };
    ```

The first generic parameter of [`DataProviderDataType`](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_data-provider.model.DataProviderDataType.html) is the "selector". It is some sort of identifier for indexing into the data in your `DataProvider`. The second generic parameter is the data type you will return via a `get` method. The third generic parameter is the data type you will accept via a `set` method. If your data provider won't allow getting or setting a particular data type, you can specify the parameter as `never`.

2. In the same `d.ts` file, create a type that uses the new type from the previous step with the `IDataProvider` interface and includes any documentation you want users to see.

    ```ts
    /**
     * Service that reads and writes custom footnote data
     *
     * Use the "myExtension.footnotes" data provider name to access the service.
     */
    export type IFootnoteEnhancementService = IDataProvider<FootnoteProviderDataTypes>;
    ```

3. In the same `d.ts` file, declare your data provider name.

    ```ts
    export interface DataProviders {
      /** Use this to work with custom footnotes */
      'myExtension.footnotes': IFootnoteEnhancementService;
    }
    ```

3. Create a class that derives from [`DataProviderEngine`](https://paranext.github.io/paranext-core/papi-dts/classes/shared_models_data-provider-engine.model.DataProviderEngine.html) and implements the type from step 1. The [return values of your `set` functions](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_data-provider.model.DataProviderUpdateInstructions.html) indicate whether subscribers need to call `get` again to refresh to the latest data. If your data provider doesn't allow `set` or `get` calls, you can throw an error in the body of the function. However, you must define a `get` and `set` call for each data type.

    ```ts
    class FootnotesDataProviderEngine
      extends DataProviderEngine<FootnoteProviderDataTypes>
      implements IDataProviderEngine<FootnoteProviderDataTypes>
    {
      async getFootnotes(scriptureReference: ScriptureReference): Promise<string[]> {
        // body of function
      }

      async setFootnotes(scriptureReference: ScriptureReference, footnotesToSave: string[]): Promise<DataProviderUpdateInstructions<FootnoteProviderDataTypes>> {
        // body of function
      }
    }
    ```

4. [Register the data provider engine](https://paranext.github.io/paranext-core/papi-dts/interfaces/shared_services_data-provider.service.DataProviderService.html#registerengine) using the same name as declared in step 3.

    ```ts
    const dataProvider = await papi.dataProviders.registerEngine('myExtension.footnotes', new FootnotesDataProviderEngine());
    ```

5. Ensure that when your extension is deactivated, your data provider is disposed. This can be done easily by adding it to `context.registrations` in your [`activate()`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#extension-activate-function) function.

    ```ts
    context.registrations.add(dataProvider);
    ```

</details>

***

### Launch a new process
<details>
<summary><i>Click here for details</i></summary>

1. Modify your [`manifest.json`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson) file to add `createProcess` to the `elevatedPrivileges` array.

    ```json
    "elevatedPrivileges": ["createProcess"],
    ```

2. Make sure you declare the `ExecutionActivationContext` parameter of your [`activate()`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#extension-activate-function) function. This should be in your `main.ts` file (or whatever other file you defined as ["main" in your `manifest.json`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template)).

    ```ts
    export async function activate(context: ExecutionActivationContext) {
    ```

3. Update your `activate` function to call [`fork`](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_create-process-privilege.model.PlatformFork.html) or [`spawn`](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_create-process-privilege.model.PlatformSpawn.html). Note that if `createProcess` is not included in your `manifest.json` file, then `context.elevatedPrivileges.createProcess` will be `undefined`.

    ```ts
    if (context.elevatedPrivileges.createProcess)
      context.elevatedPrivileges.createProcess.spawn(context.executionToken, 'commandToRun', ['arg1', 'arg2'], { stdio: ['pipe', 'pipe', 'pipe'] });
    ```

**Note: Any process directly created using `elevatedPrivileges.createProcess` will be terminated when the application closes. If you create any additional processes from within these processes, those "second level processes" will not be automatically terminated.**

**Note: Remember that the application runs on Windows, macOS, and Linux. If you need to differentiate what you run based on OS, you can use [`createProcess.osData`](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_create-process-privilege.model.OperatingSystemData.html) to determine which OS you are running on.**
</details>

***

### Manage other extensions
<details>
<summary><i>Click here for details</i></summary>

1. Modify your [`manifest.json`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson) file to add `manageExtensions` to the `elevatedPrivileges` array.

    ```json
    "elevatedPrivileges": ["manageExtensions"],
    ```

2. Make sure you declare the `ExecutionActivationContext` parameter of your [`activate()`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#extension-activate-function) function. This should be in your `main.ts` file (or whatever other file you defined as ["main" in your `manifest.json`](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template)).

    ```ts
    export async function activate(context: ExecutionActivationContext) {
    ```

3. Add code to manage extensions using [`context.elevatedPrivileges.manageExtensions` functions](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_manage-extensions-privilege.model.ManageExtensions.html) as appropriate. Note that if `manageExtensions` is not included in your `manifest.json` file, then `context.elevatedPrivileges.manageExtensions` will be `undefined`.

</details>

***

### Determine if a value is of type PlatformError
<details>
<summary><i>Click here for details</i></summary>

`PlatformError` is an error type with stronger typing of properties than `Error`. It is used to represent errors that are returned by the platform. You can see this error when subscribing to data from various sources including project data and settings. You can check if a value is a `PlatformError` object using `isPlatformError()`. This function accepts a value and returns `true` if the value is a `PlatformError` and `false` otherwise.

1. Import `isPlatformError()` from the `platform-bible-utils` library.

    ```ts
       import { isPlatformError } from 'platform-bible-utils`;
    ```

2. Check if a value is a `PlatformError`, in this example we use a setting value.

    ```ts
       const [setting, setSetting] = useSetting('helloWorld.personName', 'Kathy');
       if (isPlatformError(setting)) return '';
    ```

</details>

***

### Connect and use a SQLite database
<details>
<summary><i>Click here for details</i></summary>

Extensions can use the [database service](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_database.service-model.IDatabaseService.html) on the PAPI that allows extensions to connect SQLite databases and run queries on them. Extension can access it via `papi.database`. Following are some particularly important methods on the database service:

- Create a database connection using [`papi.database.openDatabase`](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_database.service-model.IDatabaseService.html#:~:text=openDatabase%3A%20function). You receive a nonce that you must use to interact with that database:

```ts
const databaseNonce = await papi.database.openDatabase(`papi-extension://my-extension/assets/my-database.db`);
```

- Close a database connection using [`papi.database.closeDatabase`](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_database.service-model.IDatabaseService.html#:~:text=closeDatabase%3A%20function). You must close the database at some point. You can close it during extension deactivation or whenever is appropriate:

```ts
await papi.database.closeDatabase(databaseNonce);
```

- Query the database and receive rows using [`papi.database.select`](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_database.service-model.IDatabaseService.html#:~:text=d.ts%3A6958-,select%3A%20function,-select(%0A%C2%A0%C2%A0%C2%A0%C2%A0 ):

```ts
const lexicalReferenceTextRows = (await papi.database.select(
        databaseNonce,
        `SELECT DISTINCT
            Id,
            SomeData,
            MyNumber
          FROM
	          MyTable;`,
      )) as {
        Id: string;
        SomeData: string;
        MyNumber: number;
      }[];
```

- Query the database and receive information about what changed with [`papi.database.run`](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_database.service-model.IDatabaseService.html#:~:text=d.ts%3A6896-,run%3A%20function,-run(%0A%C2%A0%C2%A0%C2%A0%C2%A0 )

For now, only database files that are in an extension's assets folder may be connected to the database service, which means they are all read-only. This will [likely be expanded in the near future to include some kind of read/write files](https://paratextstudio.atlassian.net/browse/PT-3231).

[Here is an example](https://github.com/paranext/paranext-core/blob/main/extensions/src/platform-lexical-tools/src/lexical-reference-text-manager.model.ts) of an extension interacting with the database service.

</details>

***

### Add a new theme (theme family or theme type)
<details>
<summary><i>Click here for details</i></summary>

An extension can add new themes using contributions. See [Themes Contributions](https://github.com/paranext/paranext-extension-template/wiki/Contributions#themes) for information about theme families and theme types, how partial theme definitions are built into full themes, and more.

1. Locate the themes contribution file for your extension. This is identified by the [`themes` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically, it is [`themes.json` in your `contributions` folder](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#example-from-extension-template).

2. This themes file is laid out as a [`ThemeFamiliesById`](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ThemeFamiliesById.html) object in JSON notation. To the top-level object, add a key/value pair representing the theme family you want to add (or add a new theme type to). The keys for this top-level object should be the theme family ID, and the values should be a [ThemeFamily](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ThemeFamily.html) object of key/value pairs representing the theme types you want to add. The keys for this second-level object should be the theme type, and the values should be a [ThemeDefinition](https://paranext.github.io/paranext-core/platform-bible-utils/interfaces/ThemeDefinition.html) object that contains the information about how the theme should look. Here is the general format to use:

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
        "foreground": "210 40% 75%",
        ...
      }
    },
    "otherType": {
      ...
    }
  },
  "myOtherThemeFamily": {
    ...
  }
}
```

3. Provide localization values for all of the [`LocalizeKey`](https://paranext.github.io/paranext-core/platform-bible-utils/types/LocalizeKey.html) values in the labels from your `themes.json` file. See [the How To about localizing strings](#localize-strings-to-another-language-in-the-application-ui) for more information. You should provide localization values for English (`en`) in addition to any other languages you are targeting.

</details>

***

### Interact with the application theme
<details>
<summary><i>Click here for details</i></summary>

An extension can interact with the application theme in many ways using [`papi.themes`](https://paranext.github.io/paranext-core/papi-dts/types/shared_services_theme.service-model.IThemeService.html). Following are some notable things you can do with the theme service:

- `papi.themes.getAllThemes` allows you to get all the available application themes

```ts
const allThemes = await papi.themes.getAllThemes();
```

- `papi.themes.getCurrentTheme` allows you to get the current application theme

```ts
const currentThemeDefinition = await papi.themes.getCurrentTheme();
```

- `papi.themes.setCurrentTheme` allows you to set the theme to a different available theme

```ts
await papi.themes.setCurrentTheme({ themeFamilyId: 'paratext', type: 'dark' });
```

- `papi.themes.getShouldMatchSystem` and `papi.themes.setShouldMatchSystem` allow you to get and set whether the current theme should automatically swap to match the system UI theme (only `light` and `dark` are supported currently). If this is `true` and the current theme family has both `light` and `dark` theme types defined, the theme will stay synced to the system UI theme.

```ts
const shouldMatchSystem = await papi.themes.getShouldMatchSystem();
...
await papi.themes.setShouldMatchSystem(true);
```

[Here is an example](https://github.com/paranext/platform-bible-sample-extensions/blob/a0bb89e40921eead30d67501f14f0d4a2a3e2f98/src/theme-selector/src/theme-selector.web-view.tsx) of an extension interacting with the theme service.

See [Themes Contributions](https://github.com/paranext/paranext-extension-template/wiki/Contributions#themes) for information about theme families and theme types, how partial theme definitions are built into full themes, and more.

</details>

***

### Add a Tab Toolbar
<details>
<summary><i>Click here for details</i></summary>

An extension can choose whether or not to include a toolbar as a part of their extension. If a WebView doesn't need an entire toolbar, there is a variant that is just the project menu that can be opened from a floating action button. The menu button icon and some of the menu items can be customized. The full toolbar is the default version of the toolbar.

## Enable toolbar in WebView

To see any version of the toolbar, first you will need to set shouldShowToolbar to true in the WebViewTapProps of your WebView. See [WebView documentation](https://github.com/paranext/paranext-core/blob/365ca8ddaedd553dbc5d6d2e742c6eda23b607e5/src/shared/models/web-view.model.ts#L222) for more information about ShouldShowToolbar.

To actually insert a toolbar into a webview, add a ```TabToolbar``` component. See [Tab Toolbar](https://github.com/paranext/paranext-core/blob/24b40cb1d5f784f8aaa1e62b2e5d5a4739c36007/lib/platform-bible-react/src/components/advanced/tab-toolbar.component.tsx#L8) for more info.

```ts
shouldShowToolbar: true,
``` 
## Default Tab Toolbar
Note: The default tab toolbar is a tab toolbar, but with preset menus and menu icons. To customize it, feel free to go to the next section, Anatomy of a Tab Toolbar.
This is a screenshot of the default tab toolbar. Note: shouldShowToolbar has to be set to true in order to see the toolbar. It has the main menu, Scripture Reference control, and a Scroll Group Selector.
<img width="1060" height="60" alt="image" src="https://github.com/user-attachments/assets/a989a5f2-0e51-4515-a575-68ea2a5cd2ba" />

## Anatomy of Tab Toolbar
![image](https://github.com/user-attachments/assets/8b487424-c0ae-4e0c-be0f-bfac6bb03823)
(Note toolbar items are just random test items to show where the groups are)

Going from the start to the end (left to right in LTR languages):
1. Project Menu: displayed as a hamburger menu (three horizontal lines) icon at the start of the toolbar. Displays project related menu items (e.g. project inventories or checks that will run on the current project). Extension developers can add custom menu items to this menu by adding them to ```projectMenuData```
1. Start Area Children: Toolbar items that will be displayed after the project menu in the toolbar item section at the start of the toolbar. This area is recommended for toolbar items related to inner navigation. Toolbar items for this section can be added as ReactNodes to ```startAreaChildren```.
1. Center Area Children: Toolbar items that will be displayed in the center toolbar item section of the toolbar. This area is recommended for toolbar items related to tools. Toolbar items for this section can be added as ReactNodes to ```centerAreaChildren```.
1. End Area Children: Toolbar items that will be displayed before the view menu in the toolbar item section at the end of the toolbar. This area is recommended for toolbar items related to secondary tools and view options. Toolbar items for this section can be added as ReactNodes to ```endAreaChildren```.
1. View Menu: displayed as a kebab menu (three vertical dots) icon at the end of the toolbar. Displays appearance and view related menu items (e.g. zoom). Extension developers can add custom menu items to this menu by adding them to ```tabViewMenuData```.
For more information, see [API documentation](https://paranext.github.io/paranext-core/platform-bible-react/functions/TabToolbar.html).

## Anatomy of Menu Variant of the Tab Toolbar
![image](https://github.com/user-attachments/assets/8e9af10a-f606-44f9-b1be-b1f96f6d7434)

1. Project Menu: displayed as a hamburger menu icon by default at the start of the toolbar. The hamburger menu icon can be replaced by another icon by setting ```menuButtonIcon```. The project menu displays project related menu items (e.g. project inventories or checks that will run on the current project). Extension developers can add custom menu items to this menu by adding them to ```projectMenuData```.
For more information, see [API documentation](https://paranext.github.io/paranext-core/platform-bible-react/functions/TabFloatingMenu.html).

</details>

***

*Are there other things you would like to see in this list? Feel free to [create a new issue](https://github.com/paranext/paranext-extension-template/issues) and describe what you think would be helpful!*