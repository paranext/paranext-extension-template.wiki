> [!NOTE]
> This page assumes you have already created your extension. If not, head over to [[Your First Extension|Your-First-Extension]].


## Running your extension in an app
To run an extension against a release build of the software, put it in:

```
~/.platform.bible/installed-extensions     # Platform
~/.paratext-10-studio/installed-extensions # Paratext 10 Studio

# On Windows, replace `~` with `%USERPROFILE%`
```

Alternatively for repos from the extension template, you can specify a path or paths to an extension while running the app by specifying the following command-line arguments:

  ```
  --extensions pathToExtension1 pathToExtension2 ...
  ```

Or for repos from the multi extension template, you can specify a path or paths to a directory in which each file or directory is an extension by specifying the following command-line arguments:
 
  ```
  --extensionDirs pathToExtensionDir1 pathToExtensionDir2 ...
  ``` 

## Debug the Backend

To debug your extension running in the **Platform.Bible** application:

1. From the root folder of the **paranext-core** repo, run `npm run package:debug`.
2. Change to the release folder. Run:
   * on Windows  `cd .\release\build\win-unpacked`.
   * on Linux  `cd ./release/build/linux-unpacked`.
   * on macOS  `cd ./release/build/osx-unpacked`.
3. Set the debugging environment variable. Run:
   * on Windows PowerShell `$env:ELECTRON_IS_DEV=1`.
   * on Linux and macOS `export ELECTRON_IS_DEV=1`.
4. Run the application:
   * on Windows `.\ParanextCore.exe --inspect-brk=5858 --remote-debugging-port=9223 --extensions <path\to\my\built\extension>`.
   * on Linux and macOS `./paranext --inspect-brk=5858 --remote-debugging-port=9223 --extensions <path/to/my/built/extension>`.
   * **Note:** Extension paths (using `--extensions` switch) can be absolute or relative to where the app is run from.
   * **Note:** Instead of using the `--extensions` switch, you can build or copy your built extension into the `./release/build/<os>-unpacked/resources/extensions/<my-extension-name>/` folder (where `<os>` is the same as in step 2).
5. In **VS Code**, add breakpoints in `main.ts` or below, i.e. in your extension backend code.
6. Go to **Run and Debug**.
7. Select _Attach to Platform app_, and click **Start Debugging**.
8. Click **Continue** - it should stop at your breakpoint.

**Note:** with these settings you have to attach the debugger (step 7) and click **Continue** (step 8) since the code halts at the beginning. This allows you to catch any subsequence backend breakpoints (this is necessary to debug Electron `main` and dependencies). If you don't wan't or need this, then replace the command-line switch `--inspect-brk=5858` with `--inspect=5858`.

## Debug the Frontend

Follow the steps above in [[Debug the Backend|Debugging-Your-Extension-in-the-Production-Application#Debug-the-Backend]].

Although in step 7 above, you can also select _Attach to Renderer_ to debug the frontend in VS Code, however, it is recommended to use the Chrome Developer Tools for debugging:
* Open the Developer Tools:
  * on Windows and Linux press _Ctrl+Shift+I_ or _F12_.
  * on macOS press _Cmd+Alt+I_ or _F12_.

## Reload Extensions When They Change

When you change and rebuild your extension, **Platform.Bible** will automaticaly restart extensions to load your changes. If that doesn't work like you expect you can always reload extensions manually:
1. In Platform.Bible, hold the _Shift_ key and click the main menu.
2. Click **Reload Extensions** to reload your extension.
