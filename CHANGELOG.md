# Changelog

## [Version 1.5.1](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.5.1) - Feature release - 2026-12-14

- Removed PYTHON38

## [Version 1.5.0](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.5.0) - Feature release - 2026-11-10

- Added Cobuild support to the SharePoint Online Lists dataset

## [Version 1.4.0](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.4.0) - Security and feature release - 2026-09-07

- Add access token refreshing for *Certificates* and *App username password*
- Add access token refreshing for *Azure Single Sign On* preset on DSS 14.5+
- Added supported Python versions: 3.12, 3.13, 3.14
- Makefile cleanup: release_info.json lines removed
- Upgrade `cryptography` to 50.0.0 and `msal` to 1.37.0 in response to security alerts

## [Version 1.3.2](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.3.2) - Bugfix release - 2026-07-08

- Add a timeout to MSAL authentication

## [Version 1.3.1](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.3.1) - Security release - 2026-04-08

- Increase the version of the package cryptography to 46.0.7 in response to CVE-2026-34073 and CVE-2026-39892

## [Version 1.3.0](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.3.0) - Security release - 2026-02-26

- Increase the version of the package cryptography to 46.0.5 and msal to 1.34.0 in response to CVE-2026-26007
- Python support changes in this version to 3.8, 3.9, 3.10 and 3.11. Support for python versions 3.5, 3.6 and 3.7 is dropped.
- Marking Site App Permission auth method as deprecated

## [Version 1.2.0](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.2.0) - Feature release - 2025-11-05

- Handles strings longer than 255 characters
    - In append mode, check whether the SharePoint column is single or multiple lines of text, and chunk accordingly the string to be uploaded
    - In overwrite mode, initially recreate the columns as single line, and convert to multiple lines if a column contains a string longer than 255 characters

## [Version 1.1.10](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.10) - Patch release - 2025-11-04

- Add legacy mode to accept percent encoded spaces ("%20") in root directory preset overwrite

## [Version 1.1.9](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.9) - Bugfix release - 2025-09-23

- Fix handling of username / password error message

## [Version 1.1.8](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.8) - Feature and bugfix release - 2025-08-29

- Add support for MSAL username / password authentication
- Activate retry on error 429 when retrieving the form digest value
- Failing when the "append recipe" incorrectly outputs to the targeted dataset

## [Version 1.1.7](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.7) - Feature release - 2025-08-13

- Enables the "Append instead of overwrite" checkbox in sync recipes for SharePoint lists

## [Version 1.1.6](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.6) - Bugfix release - 2025-04-01

- Fix issue with 255+ chars file paths. The new limit is 400 chars, imposed by SharePoint's API.

## [Version 1.1.5](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.5) - Bugfix release - 2024-12-04

- Reduce log verbosity around retry functions
- Retry every connection in case of a HTTP error 500

## [Version 1.1.4](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.4) - Feature release - 2024-07-16

- Fix writing when using presets with no root folder defined
- Limit string length to the 255 characters SharePoint limit
- Fix read and write issues with file names / paths containing # or %

## [Version 1.1.3](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.3) - Feature release - 2024-06-04

- Add login with Azure AD app certificate

## [Version 1.1.2](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.2) - Bugfix release - 2024-05-28

- Fix path creation inside read-only parent directory

## [Version 1.1.1](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.1) - Bugfix release - 2024-01-24

- Fix file creation when using username / password authentication
- Updated code-env descriptor for DSS 12

## [Version 1.1.0](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.1.0) - Feature release - 2023-11-10

- Adding an **Append to list** recipe
- Updated code-env descriptor for DSS 12

## [Version 1.0.16](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.16) - Bugfix release - 2024-01-24

- Fix file creation when using username / password authentication

## [Version 1.0.15](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.15) - Feature release - 2023-11-10

- Adding an **Append to list** recipe

## [Version 1.0.14](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.14) - Bugfix release - 2023-04-18

- Updated code-env descriptor for DSS 12

## [Version 1.0.13](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.13) - Bugfix release - 2022-10-13

- Allow file to be overwritten using export recipe without `clear before export` activated
- Fix folder creation when root path is left empty

## [Version 1.0.12](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.12) - Feature and bugfix release - 2022-07-19

- Add site path overwrite for username / password permissions presets
- Handles non JSON error pages
- Fixes possible hang on read operations

## [Version 1.0.11](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.11) - Feature and bugfix release - 2022-06-21

- Add site path overwrite for site app permissions presets
- List are placed in recycle bin instead of being deleted during overwrite operations
- Better handling of 429 and 503 errors for multiple files uploads

## [Version 1.0.10](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.10) - Feature and bugfix release - 2022-02-15

- Add option to overwrite the preset's site and/or folder root from within the custom dataset
- Deleting files now sends them to the recycle bin
- Files checked-in once uploaded
- Session reset on error 403 de-activated by default
- Only one session reset on error 403 now allowed

## [Version 1.0.9](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.9) - Feature and bugfix release - 2021-12-17

- Add support for custom domain
- Fix error message during file move
- Fix error message on file delete
- Fix apostrophe in files name

## [Version 1.0.8](https://github.com/dataiku/dss-plugin-sharepoint-online/releases/tag/v1.0.8) - Feature and bugfix release - 2021-07-09

- Improved logging
- Adds form digest value to posts
- Adds retries on get & post following connection reset by peer, throttling events (429 errors)
- Adds session reset following 403 errors
- Fix date format for DSS->SP lists
- Fix issues with trailing slash in site name
- Adds option to select the view
- Fix for short SP date format
