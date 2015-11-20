1. Get OS X Installer
 1. Open Apple App Store
 2. Search for desired version of OS X, for instance "OS X El Capitan".
 3. Click "GET" button
 4. Wait for download (El Capitan is 6.17GB)
 5. Quit OS X Installer when it starts after download
 6. The installer is now in `/Applications` for instance `/Applications/Install OS X El Capitan.app/ `
1. Make bootable OSX Installer, 2 options:
  * Local Drive:
    0. Attach drive with >=8GB space
      * As an alternative you can create a partition of your existing internal drive
    1. Open Disc Utility
    2. Select attached drive
    3. Select Erase tab
    4. Select "Mac OS Extended (Case-sensitive, Journaled)" in the "Format" dropdown
    5. Leave the name as "Untitled"
  * External Drive, >=8GB (Work In Progress)
    1. Format
    2. Install Installer
  * Internal Partition (High Level)
    1. Create Partition in Disk Utility >=8GB
    2. Install OS X Installer on new Partition
  * Netboot (Incomplete)
    1. Get an OS X Server