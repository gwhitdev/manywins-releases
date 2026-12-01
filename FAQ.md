# Frequently asked questions

### How do I run ManyWins?

Download the Windows x64 ZIP from Releases and choose **Extract All** in File Explorer. Inside the extracted folder, double-click **ManyWins.WinUI.exe**. The ZIP includes .NET and the Windows App SDK. Web playback uses Microsoft's Edge WebView2 Evergreen Runtime. [Download the latest release](https://github.com/gwhitdev/manywins-releases/releases/latest) · [Get WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

### What if double-clicking does nothing?

Try a fresh extraction of the release ZIP into an empty folder. Keep the executable beside its DLLs, `App.xbf`, `MainWindow.xbf`, and `ManyWins.WinUI.pri`. A shortcut should point to the executable in that folder. You can try this without disturbing an existing portable profile. If it still fails, include the app version and the faulting module from Windows Event Viewer → Windows Logs → Application in a bug report.

### How do I add several streams?

Use **Open tile** on Home for an individual URL. To pick several rooms from a webpage, enter its URL and choose **Browse**, then turn on **Select links** and click the links on the page. Choose **Add to wall** when ready. A wall holds up to 16 tiles. If only some links fit, the rest stay selected.

### How does chat work?

Click **Chat** on the tile you want to interact with. ManyWins shows the original chat when it can identify the panel. Otherwise, it opens the original room view in that tile. Click **Chat** again to return to the wall presentation. A site profile can also specify a provider-supported standalone chat address.

### How do I reuse a layout or adjust a site?

Choose **Save wall** beside the wall name or press **Ctrl+S**. Reopen it from **Saved walls** on Home or in Settings. For site-specific player or chat settings, use **Settings → Sites → Configure site**. Saved walls can contain the full URL you entered, including query parameters. Keep private links on your own device.

### Where can I get help?

See the [visual walkthrough](https://github.com/gwhitdev/manywins-releases/discussions/1) for illustrated steps. Ask a usage question in [Community Q&A](https://github.com/gwhitdev/manywins-releases/discussions/categories/q-a) or report a bug in [Issues](https://github.com/gwhitdev/manywins-releases/issues). To review local storage and deletion options, see the [privacy notice](PRIVACY.md).
