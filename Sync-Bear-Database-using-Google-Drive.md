It is not possible to symlink the sqlite database into the Google Drive folder. When the sqlite database is moved into the Google Drive folder and a symlink to it put in _$HOME/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/Application Data_, Bear won't open the database.

Instead, one can use a tool such as [watchman](https://facebook.github.io/watchman) to copy the database into the Google Drive folder every time it changes. Note that Bear seems to only write changes to the database when the Bear app is closed.

Install watchman:

    brew install watchman

Create a bash script in _/usr/local/bin/bear-sync.sh_ with the following content and make it executable:

    #!/bin/sh
    /usr/bin/rsync -ai "$HOME/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/Application Data" "$HOME/Google Drive/notes/bear"

Configure watchman to watch the Bear data directory:

    cd "~/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/Application Data"
    watchman watch .
    echo '["trigger", ".", {"name": "sync", "command": ["/usr/local/bin/bear-sync.sh"], "append_files": "false"}]' | watchman -j
