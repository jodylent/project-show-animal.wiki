1. Get OS X Installer
 1. Open Apple App Store
 2. Search for desired version of OS X, for instance "OS X El Capitan".
 3. Click "GET" button
 4. Wait for download (El Capitan is 6.17GB)
 5. Quit OS X Installer when it starts after download
 6. The installer is now in `/Applications` for instance `/Applications/Install OS X El Capitan.app/ `
1. Make bootable OSX Installer:
 0. Attach drive with >=8GB partition available
   * As an alternative you can create a partition of your existing internal drive
 1. Open Disc Utility
 2. Select attached drive/partition
 3. Select Erase tab
 4. Select "Mac OS Extended (Case-sensitive, Journaled)" in the "Format" dropdown
 5. Leave the name as "Untitled"
 6. Click "Erase..."
 7. Click "Erase"
 8. In Terminal execute `sudo /Applications/Install\ OS\ X\ El\ Capitan.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ OS\ X\ El\ Capitan.app --nointeraction`
2. Reboot Mac with Command(⌘) + R held down to restart in recovery
2. Select Disk Utility
2. Erase Main Drive
3. Return to main menu
3. Begin install
3. Select the installer disk
4. Begin the install process
## Notes
I am not sure you need to format the drive beforehand. As `creatinstallmedia` claims it is erasing the disk. All instructions on the internet say to do this, but all it does is give you a known disk name to start with.

NetInstall is an interesting point of investigation.