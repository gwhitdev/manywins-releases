# ManyWins privacy notice

Effective 1 December 2026. This notice covers the ManyWins 1.1.0 WinUI desktop release for Windows and its GitHub support pages. The publisher is [gwhitdev](https://github.com/gwhitdev).

## When you open a page or use chat

ManyWins loads the addresses you choose using Microsoft Edge WebView2. The website and services it loads receive the requests needed to display the page or stream. They can receive your IP address, browser information, and cookies for their site. When you sign in, post a chat message, or use a room control, the provider processes the information you submit under its own privacy policy. Opening a configured standalone chat also connects to that chat provider.

The directory and tiles share a local browser profile so your sign-in can carry across rooms on the same service. To fit a player or show chat, ManyWins examines elements of the open page on your device. The WinUI release has no publisher-operated chat archive and sends no app-usage check-ins to the publisher's telemetry service.

## What is saved on your device

Favorites, wall presets, and site profiles can store page addresses, titles, layout or audio preferences, and the settings used to recognize a site's player and chat. A saved address may contain private room identifiers or access tokens. These settings are local JSON files readable by anyone with access to the folder. WebView2 manages browser data such as cookies, permissions, and cached pages in its own profile. [Microsoft's WebView2 data-folder documentation](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/user-data-folder)

## Your choices

In the portable ZIP release, look for `UserData` beside `ManyWins.WinUI.exe`. If you set `MANY_WINS_DATA_DIR`, use that directory instead. You can inspect saved settings there. To clear an entire group of settings, close ManyWins and remove its corresponding file: `favorites.json`, `presets.json`, or `site-profiles.json`. Close the app and remove only its `WebView2Profile` folder to clear its saved browser sessions. This signs you out of sites in ManyWins. Quick Hide mutes and minimizes the app; saved data remains on disk.

To delete a message or account held by a streaming service, use that provider's controls or contact the provider. Clearing your local profile removes the copy held on your device.

## Downloads and community support

GitHub hosts the releases, issues, FAQs, privacy notice, and discussions. Visiting those pages or downloading the app connects you to GitHub. If you post, GitHub associates the post with your account and makes its content visible to other users. [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

For a question about this notice, contact the maintainer through [ManyWins support](https://github.com/gwhitdev/manywins-releases/issues). For a matter involving personal information, post only a request for a private contact route. Keep private addresses, credentials, chat messages, and other identifying details out of public issues.
