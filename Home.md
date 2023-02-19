# Welcome to the ytmusic-downloader wiki!
## Changing the target folder 
By default this script downloads music to your "**Music**" folder. And playlists in the folder named as title of playlist inside **Music** folder. To change the folder you can change the paths in the script manually or by using:
1. On **Bash/Zsh**
<p><code>sed -i 's/~/**your_folder**/g' musicdownloader.sh </code>

2. On **Android** 
<p><code>sed -i 's/\\/sdcard/**your_folder**/g' musicandroid.sh </code>

## Install dependencies
1. On **Linux/MacOS/BSD/Windows** refer to:
[yt-dlp Github](https://github.com/yt-dlp/yt-dlp#installation)

2. On **Android(termux)**
<p><code>pkg install python ffmpeg</code>
<p><code>pip install yt-dlp</code>

## Permession Denied error on Android(termux):
Give **Termux** app permission for files.