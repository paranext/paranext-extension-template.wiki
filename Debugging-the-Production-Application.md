To debug the Platform app (Windows PowerShell):

1. From the **paranext-core** repo, run `npm run package:debug`.
2. Run
   * on Windows  `cd .\release\build\win-unpacked`.
   * on Linux  `cd ./release/build/linux-unpacked`.
   * on MacOS  `cd ./release/build/osx-unpacked`.
3. Run
   * on Windows PowerShell `$env:ELECTRON_IS_DEV=1`.
   * on Linux and MacOS `export ELECTRON_IS_DEV=1`.
4. Run
   * on Windows `.\ParanextCore.exe --inspect-brk=5858 --remote-debugging-port=9223`.
   * on Linux and MacOS `./paranext --inspect-brk=5858 --remote-debugging-port=9223`.
5. In **VS Code**,  add breakpoints in `main.ts` or below.
6. Go to **Run and Debug**.
7. Select _Attach to Platform app_, and click **Start Debugging**.
8. Click **Continue** - it should stop at your breakpoint.

Although in step 7 you can also select _Attach to Renderer_ to debug the frontend in VS Code, it is recommended to use the Chrome Developer Tools for debugging.