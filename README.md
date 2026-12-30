# Mirac Repository

AltStore Classic / SideStore compatible source for Mirac's iOS apps.

## Included app entries

- Vira Emulator
- MCT Emlak
- Ustax

The app entries are intentionally drafts. Before publishing, replace:
- `YOUR-USERNAME` in URLs
- each `REPLACE_WITH_..._BUNDLE_ID` with the exact `CFBundleIdentifier` from the app's built IPA
- descriptions, icons and screenshots with the real app assets

## Publish with GitHub Pages

1. Create a public GitHub repository named `MiracRepository`.
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for Pages to publish.
5. Your source URL will be:

   `https://YOUR-USERNAME.github.io/MiracRepository/apps.json`

## Add to AltStore / SideStore

- AltStore Classic: `altstore://source?url=https://YOUR-USERNAME.github.io/MiracRepository/apps.json`
- SideStore: `sidestore://source?url=https://YOUR-USERNAME.github.io/MiracRepository/apps.json`

## Add an app release

For each app, create a GitHub Release and upload its `.ipa` file. Then add a version object at the beginning of that app's `versions` array:

```json
{
  "version": "1.0.0",
  "date": "2026-12-30T12:00:00Z",
  "localizedDescription": "Initial release",
  "downloadURL": "https://github.com/YOUR-USERNAME/MiracRepository/releases/download/v1.0.0/AppName.ipa",
  "size": 12345678,
  "minOSVersion": "15.0"
}
```

Replace the example version, date, URL, size and minimum iOS version with the real values. `size` is the exact IPA size in bytes. The version must match `CFBundleShortVersionString` in the IPA.

## Private and public distribution

GitHub Pages is public. A source hosted there is therefore public. A private GitHub Release is not a suitable anonymous download URL for a public source. If an app must remain private, keep it out of the public source and distribute it through a separate private workflow/source that the intended users can access.

## Validation

The workflow in `.github/workflows/validate.yml` checks that `apps.json` is valid JSON and that required source/app fields exist. It does not sign IPA files or verify Apple signing certificates.
