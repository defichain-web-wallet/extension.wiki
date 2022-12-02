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

Extension id:

<img width="428" alt="Screenshot 2022-12-02 at 4 30 01 PM" src="https://user-images.githubusercontent.com/107772201/205328610-93bc7c3d-4aca-4d1f-9c1a-276eee15a2fb.png">


