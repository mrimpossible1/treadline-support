# Privacy Policy — Treadline

*Last updated: December 23, 2026*

**Treadline** is built by Impossible X LLC with a strict local-first architecture.

## Data We Collect

**None.** Treadline does not require an account, does not include third-party analytics or advertising SDKs, and does not track you across apps or websites.

## On-Device Storage

All vehicle profiles, odometer readings, fuel fill-ups, receipt photos, tire tread logs, warranties, service records, and reminders are stored locally on your iPhone.

## Optional Permissions & Network Requests

Treadline only accesses the network when you explicitly trigger a feature that requires it:

- **VIN Lookup (NHTSA):** If you enter a 17-character VIN when adding a vehicle, Treadline queries the public NHTSA vPIC API solely to populate year, make, model, and engine details.
- **AutoVitals Shop Inspection Import:** If you paste a shop inspection URL, Treadline fetches that page to extract inspection findings and completed jobs. Personal owner contact fields (name and phone number) are not saved.
- **Optional Agent Webhook:** If you manually configure a personal HTTPS webhook URL under **More → Agent**, Treadline posts your due list JSON only to the URL you provide.
- **Location (When In Use):** If granted, your current location is used transiently when logging a fill-up to suggest nearby gas stations and is never sent to Impossible X LLC.
- **Camera & Photo Library:** Used exclusively on-device via Apple Vision to read gallons, price, and total from pump screens or receipts.

## Backups & Deletion

You can export or delete your entire garage at any time directly inside the app (**More**). Uninstalling Treadline removes all local app data from your device.

## Contact

Questions about privacy? Open an issue at [github.com/mrimpossible1/treadline-support/issues](https://github.com/mrimpossible1/treadline-support/issues) or email **support@impossiblefitness.com**.
