# Chrome Remote Debugging with VS Code

Microsoft provides detailed instructions for configuring remote debugging in VS Code using Chrome:

https://github.com/microsoft/vscode-chrome-debug/blob/master/README.md

## Running a Separate Debugging Instance of Chrome

If you have another instance of Chrome running and don't want to restart it, you can run the new instance under a separate user profile with the --user-data-dir option. Example: --user-data-dir=/tmp/chrome-debug. This is the same as using the userDataDir option in a launch-type config.

There are some other flags that can be helpful. By running with --no-first-run, --no-default-browser-check, and --user-data-dir you can run Chrome alongside another Chrome instance.

For example, you could run the following command to start a debuggable copy of Chrome that's separate from any other instances you might have running:

```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 
   --user-data-dir=E:\temp\chrome_debug_user_data --no-first-run --no-default-browser-check
```

Once it is up and running, you can use the vscode-chrome-debug extension to attach to this instance for debugging.