# OHMA Browser Tools Privacy Policy

Last updated: August 25, 2026

OHMA Browser Tools is an internal-use browser extension that hides configured interface elements and stops configured animations on a designated website.

## Data collection

The extension does not collect, transmit, sell, or share personal information, browsing history, website content, authentication information, communications, financial information, location, or analytics.

## Local storage

The extension uses Chrome local extension storage only to retain the last valid remote configuration and lightweight status information, including configuration version, source, enabled state, and last check time. This information remains on the user's device.

## Network requests

The extension requests one fixed HTTPS JSON configuration endpoint when an allowed page loads. The response contains only feature switches, version numbers, and CSS selectors. The response is size-limited and schema-validated. Remote content is never executed as code.

The hosting provider may process ordinary network metadata such as IP address and request time under its own privacy policy. The extension developer does not receive or maintain a separate analytics dataset from these requests.

## Permissions

- `storage`: stores validated configuration and status locally.
- Access to the designated work website: applies configured interface and animation rules only on that website.
- Access to `https://raw.githubusercontent.com/*`: retrieves the fixed remote JSON configuration.

## Changes

This policy will be updated if the extension's data practices or permissions change.

## Contact

For privacy or support questions, contact liveohma@gmail.com.
