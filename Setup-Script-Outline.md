1. Format USB
2. Install installer on USB
3. mkdir userdata on USB
4. copy ~/.ssh to USB
5. write the origin remote for /opt/boxen/repo to USB/userdata/boxen.repo
`git --git-dir /opt/boxen/repo/.git/ config --get remote.origin.url >> /Volumes/Install\ OS\ X\ Yosemite/userdata/boxen.repo`
6. Ring Bell
`tput bel`
7. Ask user if they are ready to reboot with instuctions of keys to push, first to disk utilities and then install
8. Reboot



*Future:*
* Download installer from app store
* Make the copy dirs configurable.
* Can you programatically force the next restart to disk utilities?