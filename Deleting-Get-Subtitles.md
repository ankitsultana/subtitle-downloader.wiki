# Deleting Sub-Downloader

There are only a couple of locations where the Sub-Downloader files can be located, provided you followed the instructions given in the [README](http://github.com/bk2dcradle/Sub-Downloader) or the [Site](http://bk2dcradle.github.io/Sub-Downloader). 

First is the `Sub-Downloader` folder in the home directory, which contains the scripts and

Second is `~/Library/Services' where the `Get Subtitles.workflow` exists. Delete both of them using:

    rm -rf ~/Sub-Downloader
    rm -rf ~/Library/Services/Get\ Subtitles.workflow/