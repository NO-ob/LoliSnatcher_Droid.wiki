# How booru sources work

LoliSnatcher needs at least one booru source config before you can start browsing. A booru source config tells the app which site to use and which search to start with.

## What a booru source config contains

- Name: the label you will see in the app.
- URL: the site address. If you are not sure, start with the main site URL.
- Type: the engine the site is based on. **Autodetect** is fine for many sources.
- Default tags: the search query used when you open a new tab for this source.
- Login, user ID, API key, or password: only needed for sites that support authentication or require these details.

## Creating a source

1. Open **Settings > Boorus and search > Add Booru config**.
2. Enter a clear name and the site URL.
3. Leave the type as **Autodetect**, or choose the matching type if you know it.
4. Add default tags if you want this source to start with a specific search.
5. Optional: fill in the login, user ID, API key, or password fields if needed.
6. Tap **Save Booru**. The app will check the source before saving it.

[<>]
<!-- Screenshot idea: Screenshot with example data filled in -->

## If testing fails

Testing can fail for a few common reasons:

- The URL is wrong.
- The selected type does not match the site.
- The site needs a login, API key, password, or other authentication details.
- The site (or third-party) is blocking or slowing requests. This can happen because of your network, and you may need a VPN or proxy to bypass it.

Check the URL and booru type first. If the site has account settings or API key settings, add those details and try again.

Some sites need you to sign in through a browser or complete a captcha first. Open the site from the source settings page, sign in or complete the captcha, then try saving again.

Note: WebView, the in-app browser, may not work in some app versions until you enable the setting mentioned in the next section.

## >> More source compatibility

> **Tip**
>
Versions of the app from some storefronts start with fewer source options and WebView disabled. If a source or result option looks unavailable, check the _**advanced**_ source/search settings for compatibility options. Turning them on may unlock more source options and results, depending on your setup.

## Default tags and tabs

Default tags are the starting search for new tabs of this source. They do not replace searches you type yourself.

Tabs keep their own saved search text. If you change default tags later, existing tabs usually keep what they already had until you edit them.

## Backing up sources

After setting up sources, use **Settings > Backup & Restore** to export your source configs. Keep that backup with your settings and tabs if you plan to move devices or update from an older app version.

## Questions?

If you are not sure which settings to use, ask in our Discord server: https://discord.gg/r9E4HDx9dz
