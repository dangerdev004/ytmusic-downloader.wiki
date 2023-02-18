Welcome to the ytmusic-downloader wiki!
<p> Changing the target folder </p>
By default this script downloads music to your "<b>Music</b>" folder. And playlists in the folder named as title of playlist inside <b>Music</b> folder. To change the folder you can change the paths in the script manually or by using:
1. On <b>main</b> branch
<p><dir=auto>sed -i 's/~/<b>"your_folder"</b>/g' musicdownloader.sh

2. On <b>Android</b> branch
<p><dir=auto>sed -i 's/\/sdcard/<b>"your_folder"</b>/g' musicandroid.sh

