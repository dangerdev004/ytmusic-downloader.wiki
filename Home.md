# Welcome to the ytmusic-downloader wiki!
## Changing the target folder 
By default this script downloads music to your "**Music**" folder. And playlists in the folder named as title of playlist inside **Music** folder. To change the folder you can change the paths in the script manually or by using:
1. On **Bash/Zsh**
><code>sed -i 's/~/**your_folder**/g' musicdownloader.sh </code>

2. On **Android** 
><code>sed -i 's/\\/sdcard/**your_folder**/g' musicandroid.sh </code>