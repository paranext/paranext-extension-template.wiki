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
1. TBD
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