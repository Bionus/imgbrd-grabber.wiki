# Installation

## Windows

1. Download the latest Windows installer [here](https://github.com/Bionus/imgbrd-grabber/releases/latest).
2. Launch the installer, then follow the instructions. By default, the program will be installed to "C:/Program Files/Grabber" (note that all your settings will be stored in "%USERPROFILE%/AppData/Local/Bionus/Grabber").
3. If you haven't left the "start Grabber" checked at the end of the installation, go to the installation folder, then launch "Grabber.exe" (or use the shortcut created on the desktop during the installation).



# Usage

## First launch

When you first start the program, you should be welcomed with this window:

[[images/firstlaunch.png]]

There are four fields to fill:

* Language: the interface language
* Source: the source you want to try first, you can change it later, and even select more than one at a time
* Folder: where you want to store your images
* Filename: the biggest strentgh of Grabber is its filename formatting! See the [Filename](Filename) wiki page for more details. The default value of `%md5%.%ext%` should be good at first.

Once finished, you can press the "Ok" button.

*Note: if you have ignored the window that opened at first launch, you can set these settings in "Edit > Options".
Then, go the the "Save" part. Set the "Folder" and the "Filename" fields (it is in a subpart of the "Save" part, you may need to expand it).*

You should now be seeing something like this:

[[images/start.png]]

## Searching

The upper part of the window is "divided" into two parts:

  * The search form: to make searches using tags. To insert a date, or access advanced features, you can click the "Plus" button. You can also browse other pages by changing the page value on the right.
  * Hidden form: you can show it by clicking the "+" button. Here, you have some fields to quickly change the settings (images per page and columns), the sources and "Post-filtering". Post-filtering allows you, for example, to bypass the two tags limitation of Danbooru by adding additional tags or metas (source, id, height, etc.) in this field. Note that none of these fields will be saved at exit, so if you want to definitely change the number of images per page or columns for example, you have should change them directly in the options.

After searching for something, you should see something as:

[[images/search.png]]

## Sources

The second thing to do is to choose from which boards you want to browse and download pictures. By default it will take the first (alphabetically) in the list, so it will very likely be [Behoimi](http://behoimi.org/). To change them, click on the "Sources" button on the bottom of the window. Just check the imageboards you want to get informations from, then press Ok.

**Note: if you select multiple imageboards, they will be put in one column by default. You can change this behavior by editing the "Columns" settings in the options.**

You can also merge all results to remove duplicates checking the "Merge results" option at the bottom of the window (it is useful if you browse from sites than mirror each others, while still having their own uploaders).