# Booth ID Copier

A Chrome extension for copying BOOTH product IDs from product links.

## Concept

Booth ID Copier was created to make it easier to retrieve product IDs from BOOTH URLs.

Instead of opening a product page and manually extracting its ID, you can use the browser's context menu to copy the ID directly from a product link.

## Overview

- **Platform:** Chromium-based browsers supporting Manifest V3
- **Version:** 1.3
- **Context Menu:** `Copy Booth ID`

## Features

- **Context Menu Integration** — Adds an option to the right-click menu for links.
- **Automatic ID Extraction** — Extracts the numeric product ID from URLs containing `/items/`.
- **Clipboard Copying** — Copies the extracted ID to the clipboard.
- **Failure Notification** — Displays an alert if copying fails.

## Requirements

- A Chromium-based browser with support for Manifest V3
- Permissions for context menus, scripting, and active-tab access

## How to use

1. Install the extension in your browser.
2. Open a page containing a link to a BOOTH product.
3. Right-click the product link.
4. Select `Copy Booth ID`.
5. Paste the copied ID wherever you need it.

## Important notes

- The extension extracts the numeric ID from a URL path matching `/items/` followed by digits.
- The context-menu option is available for links, but an ID is copied only when the link URL matches the expected pattern.
- The extension copies the product ID, not the entire URL.
- Clipboard access may fail depending on the browser environment or permissions.

## Development

This project was created to reduce the steps needed to retrieve BOOTH product IDs.

## Author

- vor_ges
- nur_ieren

## License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (SPDX: `PolyForm-Noncommercial-1.0.0`).

- Noncommercial use, modification, and redistribution are permitted for personal use, hobbies, research, educational institutions, nonprofit organizations, and public institutions.
- Commercial use, including use for business purposes by companies, is not permitted.
- When redistributing this software, you must include a copy of the license terms (or the URL above) and the following `Required Notice` line.
- This is a source-available license, not an open-source license as defined by the Open Source Initiative (OSI).

`Required Notice: Copyright (c) 2026 vor_ges`
