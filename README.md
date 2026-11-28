# Alium releases

Official Android releases of Alium by Marketplace Trader are attached to this repository's GitHub Releases. Alium's application source is maintained separately.

## Install

Download the APK from a GitHub Release and install it through Android. An in-place update requires the same package and signing key. Do not uninstall simply to force an update: that can erase private session and history data.

## Publish this beta

Create a pre-release with tag `v0.1.0` and attach the matching `app-release.apk` and `update.json` as release assets. The APK is supplied separately from this two-file ZIP. The displayed version is 0.1.0 but Android version code 4 is newer than the prior code 3. Do not overwrite an older release or upload private source, credentials or signing keys.

Alium's beta-aware updater checks published beta and stable releases. Both release assets are required. Users of the older stable-only updater need a manual install before beta updates can be discovered. Test a later higher-version release on Android to verify the complete update flow. The hash detects corruption, not a compromised release account.

Support: https://t.me/minecraft_group_chat_friends · https://t.me/alchemisst
Website: https://marketplacetrader.great-site.net/

Minecraft is a trademark of its respective owners. Alium is an independent community project.
