There are two main ways to install FFMPEG for the bot.
1. **[Linux/Unix]** Install FFMPEG globally for the computer from a repository.
2. **[Windows/Mac/Linux/Unix]** Download and put the folder of executable binaries in the bot folder.

# Install FFMPEG globally for the computer

## Linux/Unix
Your main repository should have a version of FFMPEG to download. You do not need any special version of FFMPEG.

Simply install FFMPEG by using your package manager. Instructions for popular distributions/setups are included below.
### apt Package Manager (Debian/Ubuntu like Raspberry Pi's)
1. Open the terminal.
2. Update packages `sudo apt update`
3. Type in your terminal `sudo apt-get install ffmpeg`

# Download and provide the path the executable binaries in the bot's config.

## Windows
1. Download a build of FFMPEG from [official FFMPEG site](https://ffmpeg.org/download.html)
    * Direct download link from mirror [gyan.dev](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z)
2. Extract the .7z archive with [7zip](https://www.7-zip.org/) or a compatible program.
3. Move the extracted folder (should be named something like ffmpeg-2xxx-xx-xx-git-xxxxxxxxxx-full_build) to the root of the bot.
The bot on startup should be able to find the folder. The bot folder should look like this:
![Finished Installation Image](https://github.com/borisliao/mbox/blob/master/images/ffmpeg_installed_root_folder.png)

## Linux/Unix
1. Download a static build of FFMPEG from [official FFMPEG site](https://ffmpeg.org/download.html)
    * Download link from mirror [johnvansickle.com](https://johnvansickle.com/ffmpeg/). Choose the correct architecture for your system.
2. Extract the tar.xz archive.
3. Move the extracted folder (should be named something like ffmpeg-git-xxxxxxxx-xxxxx-static) to the root of the bot.
The bot on startup should be able to find the folder. The bot folder should look something like this (however the name of the folder should be different):
![Finished Installation Image](https://github.com/borisliao/mbox/blob/master/images/ffmpeg_installed_root_folder.png)

## Linux/Unix
1. Download a static build of FFMPEG from [official FFMPEG site](https://ffmpeg.org/download.html)
    * Download link from mirror [johnvansickle.com](https://johnvansickle.com/ffmpeg/). Choose the correct architecture for your system.
2. Extract the tar.xz archive.
3. Move the extracted folder (should be named something like ffmpeg-git-xxxxxxxx-xxxxx-static) to the root of the bot.
The bot on startup should be able to find the folder. The bot folder should look something like this (however the name of the folder should be different):
![Finished Installation Image](https://github.com/borisliao/mbox/blob/master/images/ffmpeg_installed_root_folder.png)

## Mac
1. Download a static build of FFMPEG from [official FFMPEG site](https://ffmpeg.org/download.html)
    * Direct download link from mirror [evermeet.cx](https://evermeet.cx/ffmpeg/get/zip).
2. Extract the zip archive.
3. Move the extracted folder (should be named something like ffmpeg-xxxxxx-xxxxxxxxxxxx) to the root of the bot.
The bot on startup should be able to find the folder. The bot folder should look something like this (however the name of the folder should be different):
![Finished Installation Image](https://github.com/borisliao/mbox/blob/master/images/ffmpeg_installed_root_folder.png)

