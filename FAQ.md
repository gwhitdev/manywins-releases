# Frequently asked questions

### How do I install or update ManyWins?

Download the Windows x64 MSI from the latest GitHub release and check it against the attached SHA-256 file. Run the MSI and choose **Upgrade** if setup detects an earlier MSI installation. Setup installs Microsoft Edge WebView2 Evergreen if required. That download needs internet access. [Latest GitHub release](https://github.com/gwhitdev/manywins-releases/releases/latest)

For an existing GitHub MSI installation, you can also go to **Settings → About** and check the **Stable** channel. Microsoft Store installations receive updates through the Store.

### What if the MSI or the app will not open?

Check that Windows is x64 and the downloaded file ends in `.msi`. If ManyWins is already installed through the MSI, rerun the same version and choose **Reinstall** to repair the app files. If the app still fails to open, include the ManyWins version, Windows version, and any faulting module shown under **Windows Logs → Application** in Event Viewer when filing a report.

### How do I add several streams?

Use **Open tile** on Home for an individual URL. To pick several rooms from a webpage, enter its URL and choose **Browse**, then turn on **Select links** and click the links on the page. Choose **Add to wall** when ready. A wall holds up to 16 tiles. If only some links fit, the rest stay selected.

### What is the difference between Fit and Crop?

**Fit player** brings a room’s player forward inside its tile. **Layout → Crop to stream** hides the surrounding pages across the wall. With **Automatic grid**, portrait and landscape players keep their proportions as you resize. **Show full room** restores a tile’s original page for sign-in or site controls. [Current screenshots](README.md#manywins-1223-in-action)

### How does chat work?

Click **Chat** on the tile you want to interact with. ManyWins shows the original chat when it can identify the panel. Otherwise, it opens the original room view in that tile. Click **Chat** again to return to the wall presentation. A site profile can also specify a provider-supported standalone chat address.

### How do I reuse a layout or adjust a site?

Choose **Save wall** beside the wall name or press **Ctrl+S**. Reopen it from **Saved walls** on Home or in Settings. For site-specific player or chat settings, use **Settings → Sites → Configure site**. Saved walls can contain the full URL you entered, including query parameters. Keep private links on your own device.

### Where can I get help?

See the [visual walkthrough](https://github.com/gwhitdev/manywins-releases/discussions/1) for illustrated steps. Ask a usage question in [Community Q&A](https://github.com/gwhitdev/manywins-releases/discussions/categories/q-a) or report a bug in [Issues](https://github.com/gwhitdev/manywins-releases/issues). To review local storage and deletion options, see the [privacy notice](PRIVACY.md).
