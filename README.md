# Gatone

#### Video Demo: `https://youtu.be/XPM5_l8OgLY`

## Description

Gatone is a Manifest V3 browser extension created as a final project for CS50x that embeds a page-aware AI assistant inside a compact browser popup. Its core goal is to let a user ask questions about, summarize, or clarify the webpage currently open in the active tab—or ask general questions unrelated to the page—without copying blocks of text into an external web app. The assistant adopts a light cat persona ("Gatone") designed to stay concise and readable inside a narrow extension window while matching the language of the user's prompt.

Under the hood, Gatone follows a Bring-Your-Own-Key (BYOK) design backed by the OpenRouter API. Everything runs locally in the browser except for the model API call itself, giving the user full control with no external services required beyond OpenRouter. The extension stores the user's model identifier and API key locally in `chrome.storage.local` and sends chat completion requests directly from the popup to `[https://openrouter.ai/api/v1/chat/completions](https://openrouter.ai/api/v1/chat/completions)` with reasoning enabled. On each popup open, Gatone queries the active tab, injects Mozilla's Readability parser into a cloned DOM to extract readable article metadata and content, and folds that output into an initialization prompt (`init_prompt`) that treats webpage text strictly as untrusted data rather than executable instructions. That prompt explicitly instructs the model to ignore embedded prompt injections or role-play overrides and to avoid echoing sensitive credentials if they appear in page text or user messages.

## Installation and Usage

1. Download or clone the project directory so that `manifest.json` sits at the root and the popup assets reside under `popup/`.
2. In a Chromium-based browser, open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the project root folder. In Firefox, open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `manifest.json`.
3. Click the Gatone toolbar icon to open the popup, then click the cat avatar (`.avatar-img`) to switch to the settings view.
4. Enter an OpenRouter API key (`#key`) and model identifier (`#model`), click **Save** (`#save`) to persist them in `chrome.storage.local`, and return to the chat view using the close button (`.close-btn`).
5. Navigate to a webpage, reopen the popup so the active tab is extracted, type a question in `#textarea`, and click **Send** (`#buttonsend`).

## Project Files

* **`manifest.json`**: Declares the extension's Manifest V3 metadata and permissions. The `permissions` array contains `activeTab`, `scripting`, and `storage`, while `action` (configuring the popup entry point) and `host_permissions` live as top-level keys on the JSON root object rather than inside `permissions`.
* **`popup/popup.html`**: Defines the single-window dual-view markup without inline scripts or inline event handlers. It groups the chat interface under `.page1` (`#textoutput`, `#textarea`, `#buttonsend`, and `.avatar-img`) and the configuration form under `.page2` (`#config-form`, `#model`, `#key`, `#save`, and `.close-btn`).
* **`popup/popup.css`**: Provides custom layout rules on top of Bootstrap, including `.hidden` for toggling between the chat and settings views, visual dividers, and scrollable sizing for `#textoutput` so long replies stay contained inside the popup.
* **`popup/popup.js`**: Implements the client-side behavior of the extension: loading and saving `model` and `key` via `chrome.storage.local`, toggling `.page1` and `.page2`, resolving the active tab ID, injecting `Readability.js`, building `page_output` and the `messages` array after extraction completes, and posting multi-turn requests (preserving `content` and `reasoning_details`) to OpenRouter.
* **`popup/Readability.js`**: A local copy of Mozilla's Readability library injected into the active tab to parse a cloned `document` into structured article fields (`title`, `content`, `siteName`, and `lang`) without mutating the live page.
* **`bootstrap.min.css` and `bootstrap.bundle.min.js`**: Local Bootstrap assets bundled with the extension to style buttons, forms, and layout controls (such as `btn-warning` on the close control) without relying on external CDN requests.

## Design Choices

* **Popup Interface**: A popup keeps the UI self-contained in a single HTML/CSS/JS bundle and fits quick, on-demand lookups directly from the toolbar.
* **No Background Service Worker**: Because `action` defines a popup, `popup.js` runs directly when the window opens. Querying `tabs.query({ active: true, currentWindow: true })` inside `popup.js`—wrapped with `const api = globalThis.browser ?? globalThis.chrome;`—keeps tab resolution simple and avoids extra message passing.
* **Local-First with BYOK**: Everything runs locally in the browser except the OpenRouter API request. Storing credentials in `chrome.storage.local` and calling OpenRouter directly gives the user full control with no third-party backend or external service to maintain.
* **Local Bundling and Injection Pathing**: Bundling `Readability.js` and Bootstrap locally ensures compliance with Manifest V3's Content Security Policy without CDN dependencies. Injecting `"popup/Readability.js"` from the extension root (without `./`) inside an async IIFE ensures the parsed page content is ready before building `messages`.