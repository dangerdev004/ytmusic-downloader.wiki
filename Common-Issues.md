
# Welcome to the ytmusic-downloader wiki!
## Changing the target folder 
By default this script downloads music to your "**Music**" folder. And playlists in the folder named as title of playlist inside **Music** folder. To change the folder you can change the paths in the script manually or by using:
1. On **Bash/Zsh**
<p><code>sed -i 's/~/your_folder/g' musicdownloader.sh </code>

2. On **Android** 
<p><code>sed -i 's/\\/sdcard/your_folder/g' musicdownloader.sh </code>

#### Or you can do it manually with a text editor

## Install dependencies
1. On **Linux/MacOS/BSD/Windows** refer to:

[yt-dlp Github](https://github.com/yt-dlp/yt-dlp#installation)

[ffmpeg Website](https://ffmpeg.org/download.html)

[For running shell scripts on windows](https://git-scm.com/downloads)


2. On **Android(termux)**
<p><code>pkg install python ffmpeg</code>
<p><code>pip install yt-dlp</code>

## Music player unable to detect songs on Android
There are a number of ways to solve this problem these are as follows:
- Use [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc) / [Oto Music](https://play.google.com/store/apps/details?id=com.piyush.music) / [Vinyl Music](https://f-droid.org/en/packages/com.poupa.vinylmusicplayer/) on android or
  - On Oto Music/Vinyl Music Player you have to scan media folder manually.
                        <p>**OR**</p>
- Move <code>**.mp3**</code> file to some other location and back to music folder
  - For playlists just move the <code>**.m3u**</code> file then back in music folder

#### Note: It is not necessary to use music folder but most music players search there only. It also keeps your files organized.

## Permession Denied error on Android(termux):
Give **Termux** app permission for files.

## How to run shell scripts on windows 
There are plenty of ways to do so but the best way is git bash.
1. Download **Git** from the link above
2. Open Git Bash (Automatically installed with **git** setup)
3. Clone the repo in the folder. User specific folder is recommended for ease of use. You can also download zip and extract it.
4. Go to git bash and run the script as normally (Read README)

## FFmpeg error on windows
This is a common error
1. Locate where you installed ffmpeg if downloaded using winget go to %localappdata%\Microsoft\Winget\Packages\ **FFmpeg Folder** \bin
2. Go to Settings > System > About > Advanced System Settings > Environment Variables > System Variables
3. Select ****PATH**** variable > Edit > New > Enter the location of **bin** in **ffmpeg folder**
4. Click OK
5. Click Ok
6. Click Apply and close the windows
7. Open powershell/CMD and type 
   <p><code>ffmpeg -version</code></p>
   
   If you get info of ffmpeg then ffmpeg is installed correctly for entire system.  
