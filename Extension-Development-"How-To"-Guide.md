# As an extension developer, how do I ...

***

### Add a new application setting
<details>
<summary><i>Click here for details</i></summary>
1. TBD
</details>

***

### Add a new project setting
<details>
<summary><i>Click here for details</i></summary>
1. TBD
</details>

***

### Localize strings to another language in the application UI
<details>
<summary><i>Click here for details</i></summary>

1. Select the target locale for localizing values. The locale will need to be identified as a [BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag). Normally a 2 letter language code (e.g., `pt` for Portuguese) would be a good choice. However, if you are trying to localize for a particular language variant that could meaningfully different between members of the same language community, you might want to be more specific (e.g., `pt-BR` for Brazilian Portuguese).

2. Identify the `LocalizeKey` values that you want to localize. These will all be of the form `%_____%`. That is, they all start and end with a percentage sign (`%`). Values from the core platform will mostly be defined in the [`en.json` file in `paranext-core`](https://github.com/paranext/paranext-core/blob/main/assets/localization/en.json).

3. Locate the localized string contribution file for your extension. This is identified by the [`localizedStrings` value in your `manifest.json` file](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#manifestjson). Typically it is `localizedStrings.json` in your `contributions` folder.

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

**NOTE: Localized strings are all part of a global namespace in the application. If you provide a localization value for a given `LocalizeKey`, that localization value will be used everywhere in the application that uses the same `LocalizeKey`. It doesn't matter what code (e.g., the core platform, your extension, a different extension, etc.) is displaying the string.**
</details>

***

### Add menu items to the application
<details>
<summary><i>Click here for details</i></summary>
1. TBD
</details>

***

### Add a new type of data to the application
<details>
<summary><i>Click here for details</i></summary>
1. TBD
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

**Note: Any process directly created using `elevatedPrivileges.createProcess` will be terminated when the application closes. If you create any additional processes from within these process, those "second level processes" will not be automatically terminated.**

**Note: Remember that the application runs on Windows, macOS, and Linux. If you need to differentiate what you run based on OS, you can use [`createProcess.osData`](https://paranext.github.io/paranext-core/papi-dts/types/shared_models_create-process-privilege.model.OperatingSystemData.html) to determine which OS you are running on.**
</details>

***

### Manage other extensions in the application
<details>
<summary><i>Click here for details</i></summary>
1. TBD
</details>

***

*Are there other things you would like to see in this list? Feel free to [create a new issue](https://github.com/paranext/paranext-extension-template/issues) and describe what you think would be helpful!*