# Firefox

- [MDN - Browser Extension Docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)
- [Firefox Source Docs - about:debugging](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/index.html)
- [MDN - storage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage)
- [MDN - manifest.json](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json)
  
  > It is a JSON-formatted file, with one exception: __it is allowed to contain "//"-style comments.__

- [MDN - icons](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/icons)

  > You can use SVG and the browser will scale your icon appropriately. There are currently two caveats though:
  > 1. You need to specify a viewBox in the image. E.g.: `viewBox="0 0 48 48"` [for size `"48"`]
  > 2. Even though you can use one file, you still need to specify various size of the icon in your manifest.

- [MDN - Debugging - Developer tools toolbox](https://extensionworkshop.com/documentation/develop/debugging/#developer-tools-toolbox)
- [MDN - Options page](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/user_interface/Options_pages)

  Note: `console.log()` output on Add-on Preferences pages are __NOT visible__ in the usual debugging console. They __ONLY appear__ in the __developer toolbox console__

- [MDN - Submitting an add-on](https://extensionworkshop.com/documentation/publish/submitting-an-add-on/)

- [Extension Workshop - Developing extensions for Firefox for Android](https://extensionworkshop.com/documentation/develop/developing-extensions-for-firefox-for-android/)

Examples

- [MDN - Your first Extension](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension)
- [MDN - Your second Extension](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_second_WebExtension)
- [MDN - Implement a settings page](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Implement_a_settings_page)

# Chrome

- [Chrome - Getting Started with Extensions](https://developer.chrome.com/docs/extensions/get-started?hl=de)
- [Chrome - Publish in Chrome Web Store](https://developer.chrome.com/docs/webstore/publish?hl=de)

manifest.json

- [manifest.icons](https://developer.chrome.com/docs/extensions/reference/manifest/icons?hl=de)

  > Achtung:WebP- und SVG-Dateien werden nicht unterstützt.


Chrome Web Store
- [Developer Agreement](https://developer.chrome.com/docs/webstore/program-policies/terms)
- [Datenschutzerklärung](https://policies.google.com/privacy?hl=de)
- [Program Policies](https://developer.chrome.com/docs/webstore/program-policies)
  - [Best Practices and Guidelines](https://developer.chrome.com/docs/webstore/program-policies/best-practices)
  - [Code Readability Requirements](https://developer.chrome.com/docs/webstore/program-policies/code-readability)
  - [Additional Requirements for the Manifest V3](https://developer.chrome.com/docs/webstore/program-policies/mv3-requirements)

Examples

- [Chrome - The hello world Extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world?hl=de)
- [Chrome - Execute scripts on each page Extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/scripts-on-every-tab?hl=de)

# Cross-Browser

- [MDN - Build a cross-browser extension](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Build_a_cross_browser_extension)

> So, how do you take advantage of promises easily? The solution is to code for Firefox using promises and use the [WebExtension browser API Polyfill](https://github.com/mozilla/webextension-polyfill/) to address Chrome, Opera, and Edge.
> 
> To use the polyfill, install it into your development environment using npm or download it directly from [GitHub releases](https://github.com/mozilla/webextension-polyfill/releases).
>
>Then, reference browser-polyfill.js in:
>
> - `manifest.json` to make it available to background and content scripts.
> - HTML documents, such as `browserAction` popups or tab pages.
> - The `executeScript` call in dynamically-injected content scripts loaded by `tabs.executeScript`, where it hasn't been loaded using a `content_scripts` declaration in `manifest.json`.
