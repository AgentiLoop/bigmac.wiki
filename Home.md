Welcome to the bigmac2 wiki!

This page is very helpful:
https://support.apple.com/en-us/HT211983

`cd '/Volumes/Untitled'`

`mkdir -p private/tmp`

`cp -R '/Install macOS Big Sur.app' private/tmp`

`cd 'private/tmp/Install macOS Big Sur.app'`

`mkdir Contents/SharedSupport`

`curl -L -o Contents/SharedSupport/SharedSupport.dmg http://pathto/InstallAssistant.pkg`
