# Cardmarket Auto-Login

Fill and submit the Cardmarket sign-in form from a browser profile you control. Use the popup to save credentials or pause automatic sign-in.

[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/cardmarket-auto-login/kppldlpohijhbmnnkiooihblfkhgbjjl) · [Privacy](docs/privacy-policy.md) · [Source](content.js)

![Cardmarket popup with username, password and automatic sign-in toggle](docs/images/auto-login.webp)

## Installation

Use the store link above in Chrome. For development, clone this repository, open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select the directory containing [manifest.json](manifest.json). Other browsers have not been verified here.

1. Open the extension popup in your own browser profile. Enter your Cardmarket username and password and choose **Save credentials**.
2. Enable automatic sign-in and visit [Cardmarket](https://www.cardmarket.com/). Check the address before entering any credentials. Complete any additional verification the site requires.
3. To pause, switch off auto-login. To replace the saved login, save a new pair. To remove the extension's local data, uninstall it from `chrome://extensions`. Disabling alone retains the saved values.

## Permissions and limits

| Permission | Reason |
| --- | --- |
| `storage` | Keep the username, encrypted password and toggle in the local browser profile. |
| `activeTab` | Refresh the active page after a toggle change. |
| Site access | Run the form handler on matching pages at `*.cardmarket.com`. |

The [popup](popup.js) encrypts the password using Web Crypto. The username and supporting data remain in the same profile so the [page script](content.js) can fill the form automatically. Anyone who controls that profile may be able to sign in. Avoid shared or untrusted profiles. Changing a password on the site does not update the stored copy.

## Development checks

Load a temporary profile. Confirm the empty popup displays correctly, the switch survives closing the popup and the disabled state leaves the form alone. Use a test account for sign-in and redact screenshots before reporting an issue.

[MIT license](LICENSE) · [Support the project](https://ko-fi.com/firstlight)
