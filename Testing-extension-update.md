To install extension:
* open chrome
* go to chrome://extensions
* turn on Developer mode
* click on Load unpacked
* navigate to extension root directory



To update the existing installation the "key" entry in the manifest.json of the new version must match the one in manifest.json of the old version. To find the key:
* got the user data directory (https://chromium.googlesource.com/chromium/src/+/HEAD/docs/user_data_dir.md)
* navigate to the desired profile directory ("Default" if not using profiles; "Profile 1", "Profile 2", etc if using profiles)
* navigate to Extensions/[extension_id]/[version]
* open manifest.json and copy the value under "key" entry
* paste the copied data to the manifest.json in the unpacked extension ([extension_dir]/manifest.json)
