# Welcome to the ytmusic-downloader wiki!
## Install dependencies
1. On **Linux/MacOS/BSD/Windows** refer to:
>[yt-dlp Github](https://github.com/yt-dlp/yt-dlp#installation)

>[ffmpeg website](https://ffmpeg.org/download.html)

>[install python](https://www.python.org/downloads/)


2. On **Android(termux)**
<p><code>pkg install python ffmpeg</code>
<p><code>pip install yt-dlp</code>

## Music player unable to detect songs on Android
There are a number of ways to solve this problem these are as follows:
1. Use VLC on android or
2. Move <code>**.mp3**</code> file to some other location and back to music folder
3. For playlists just move the <code>**.m3u**</code> file then back in music folder

#### Note: It is not necessary to use music folder but most music players search there only. It also keeps your files organized.

## Permession Denied error on Android(termux):
Give **Termux** app permission for files.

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


