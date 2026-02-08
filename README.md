# Apple Ruined Pixelmator Pro

Pixelmator was my favorite image editing software for the longest time because it didn't require a subscription, but then Apple bought it and now it requires a subscription.

Anyways, I still had the old free-trail .dmg for the orginal app on my Mac, so I've uploaded it here as a release.

Again, it is the free trial version, so you'll need a a plist file (basically a cron job on Mac) that automatically deletes a file in order to for the trial not to run out.

The command it runs is:
``` bash
rm ~/Library/Group\ Containers/4R6749AYRE.com.pixelmator/Library/Preferences/4R6749AYRE.com.pixelmator.plist
```

(You should see the app reset to "7 days remaining" on the trial after running ^)

The plist file:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.pixelmator</string>

    <key>ProgramArguments</key>
    <array>
        <string>/bin/rm</string>
        <string>-f</string>
        <string>/Users/erichmond_33/Library/Group Containers/4R6749AYRE.com.pixelmator/Library/Preferences/4R6749AYRE.com.pixelmator.plist</string>
    </array>

    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>23</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
</dict>
</plist>
```
