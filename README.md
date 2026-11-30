# SSL Gold Cup – Team Files

Static page that lets teams browse the Teams folders on Google Drive by team, by group or by folder.

* The file list is served live by the Google Apps Script project **SSL Gold Cup Team Files Index** (account michael.kolodziej@starsailors.com). It refreshes on a schedule (see `SCHEDULE` in the script) and returns JSON; its web-app URL is `dataUrl` in `config.json`.
* `config.json` – round, groups, team names and folder labels shown on the page.

## New folder / new round
* New subfolder inside a listed folder: nothing to do.
* New top-level folder or new round: add it to `folders` (and `groups`) in BOTH the Apps Script `CFG` and `config.json`; in Apps Script use Deploy → Manage deployments → edit → New version.
