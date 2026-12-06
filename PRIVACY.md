# ManyWins privacy notice

Updated 6 December 2026. This notice covers the ManyWins desktop app for Windows, including the GitHub downloads and the Microsoft Store edition. The publisher is [gwhitdev](https://github.com/gwhitdev).

## Websites, streams, and sign-in

ManyWins opens the addresses you choose in Microsoft Edge WebView2. Those websites and their embedded services can receive your IP address, browser information, and their own cookies. When you sign in, verify your age, use chat, or interact with a stream, the website handles the information you provide under its own privacy policy. The publisher does not receive your sign-in details, age-verification submissions, or chat messages through ManyWins.

The Browse view and wall tiles share a local WebView2 profile so you can stay signed in to the same site. ManyWins examines the open page on your PC to fit players and show the site's controls. [Microsoft WebView2 data folders](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/user-data-folder)

## What stays on your PC

Bookmarks, saved walls, and site profiles can contain page addresses, titles, and your settings. A saved address can include a private room identifier or access token. Keep saved files private. When you export a wall, ManyWins shows the addresses the file will contain. Review the list and share the file only with people you choose.

ManyWins can save small screenshots of saved sites and walls on your PC. In **Settings → Previews**, turn off **Show local thumbnail previews** to hide them and stop saving new ones. To remove the existing images, close ManyWins and delete the **Thumbnails** folder in the app data directory.

Recent diagnostic logs are stored in the **Logs** folder on your PC. Logs record app events, timestamps, status codes, and performance counters. They do not include browsing URLs, credentials, cookies, chat messages, or page contents. ManyWins rotates these files and keeps up to 5 MiB. Close ManyWins before deleting them. ManyWins keeps diagnostic logs on your PC. It does not automatically upload them or send publisher crash reports.

## One-time setup count in GitHub releases

In GitHub version 1.2.24, a new app setup displays a notice before sending a count. **Send a one-time setup count** is on by default and can be turned off for free at **Settings → Privacy**. The notice opens that page directly. Turning the count off does not change what you can do in the app. The app does not send a count on the first launch or count existing profiles when updating.

If the setting is left on, the app makes one attempt to send an HTTPS request on a later launch. The only data ManyWins adds to the request is a freshly generated random receipt. This receipt is not an installation or device identifier and is not reused for later activity. Cloudflare processes connection data, including your IP address, to handle the request. The counter does not store IP addresses, location, account details, stream links, or app or Windows version. It retains a hash of the receipt briefly for duplicate prevention and removes expired hashes from the live database by hourly cleanup. Cloudflare database recovery copies may retain older snapshots for the database's recovery window. We keep the daily UTC totals to understand whether new setups open successfully and improve setup reliability. We do not use this count for advertising, campaign attribution, or tracking individuals.

**Share optional usage statistics** is separate and remains off unless you choose to turn it on. In GitHub builds with this Privacy page, you can change it there; earlier builds may put it under **Settings → Diagnostics**.

## Microsoft Store adoption reporting

The publisher may use aggregate installation reports from Microsoft Store Partner Center to understand Store adoption. Builds without the one-time counting checkbox do not send an app-side first-open request or create or read its local count marker. This reporting is separate from optional usage statistics.

### Older Store builds with a first-open count checkbox

Starting with version 1.2.15, in Store builds that still show the one-time counting checkbox, the first time you open a fresh Store installation, ManyWins offers **Count this installation once**. It starts selected. Clear it before choosing **Continue**, or choose **Keep off**, to skip the count. ManyWins records the choice locally with a status flag. Existing app profiles are skipped when updating.

If you continue with the count selected, ManyWins sends one empty HTTPS request to our Cloudflare-hosted counter. The request carries no installation ID, app or Windows version, or browsing activity. Cloudflare receives the network information needed to handle the request, including your IP address. The counter stores only the UTC date and the total number of first opens for that date. We use the daily totals to understand adoption of the Store version and improve how we distribute and support ManyWins. The database has no individual first-open record to look up or remove.

## Optional app check-ins, usage statistics, and feedback

On GitHub builds and Store versions with **Settings → Diagnostics → Send anonymous usage data**, that setting controls recurring installation check-ins and starts off. When enabled, ManyWins sends a random installation ID, its app version, your Windows version, the install type, and the total number of wall launches to the publisher's Cloudflare-hosted service. The service keeps the installation record and daily activity counts so the publisher can see usage and version adoption. Cloudflare receives network information needed to handle the request. ManyWins does not include your IP address in the stored check-in record or send room links, chat, passwords, or cookies in these installation check-ins. Turning the setting off stops future check-ins. [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/)

If your build offers **Share optional usage statistics**, it starts off. The interactive GitHub MSI offers an unchecked box during setup. The Microsoft Store edition offers its own opt-in on first launch. In older Store builds that show a one-time first-open count, the two options are separate. You can also change it under **Settings → Diagnostics**. When you turn it on, ManyWins reports whole minutes the app has been open using a random session ID. Its Cloudflare service estimates your country, region, and nearest city from your connection. This can reflect a VPN or internet provider location. ManyWins does not request GPS or include your IP address in its usage statistics records.

ManyWins separately counts visits to verified public streams. It checks the public video or channel identifier against a list of approved public streams. A matching stream report contains that provider identifier and a random receipt used to avoid double-counting retries. It does not include the full address, access tokens, tracking parameters, the usage session ID, or your location. The publisher's dashboard shows the last 30 days and displays location and stream groups with at least five reports. Turning off **Share optional usage statistics** stops future reports.

If your build offers **Send feedback**, ManyWins sends the title and description you enter, the app version, and a random submission ID when you select **Send**. The feedback service submits your text to the publisher's private GitHub issue tracker and keeps a short-lived delivery receipt to handle retries. It does not attach diagnostic logs or browsing history. Leave passwords, private room addresses, chat text, and other personal details out of your report.

## Finding and clearing local data

For the GitHub MSI or a portable build, look for **UserData** beside **ManyWins.WinUI.exe**. A Microsoft Store MSIX uses the **ManyWins** folder under **%LocalAppData%** by default. If you set **MANY_WINS_DATA_DIR**, use that directory instead.

To clear saved sessions, close ManyWins and remove its **WebView2Profile** folder. This signs you out of sites in ManyWins and removes the browser data held in that folder. To clear saved items, use their in-app management controls or remove the relevant data files with ManyWins closed. To delete data held by a website, use its own controls or contact the website.

## Downloads, support, and privacy requests

GitHub processes visits, downloads, and posts on the GitHub release and support pages. GitHub issues and discussions in the public release repository are visible to others. Microsoft processes Microsoft Store visits, downloads, and purchases under its own privacy statement. Microsoft may also provide app reliability reports to the publisher based on Windows diagnostic data settings. [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) · [Microsoft privacy statement](https://www.microsoft.com/en-us/privacy/privacystatement)

For a privacy question or to ask about access to or deletion of data the publisher holds, [contact ManyWins support](https://github.com/gwhitdev/manywins-releases/issues). In a public issue, ask for a private contact route and share your details only through that private route.
