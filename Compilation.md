# Introduction

Tired of waiting for the next update? Want to get the latest developer version? You can compile the program yourself.


# Windows

## Dependancies

Bullets with '`*`' are mandatory, other are optional. Note that the compiler I use is MSVC 2013. You can use MinGW or a more recent version of MSVC if it works for you. However know that this is the one I use to push releases and updates. You can also theorically replace Qt 5.3.2 by any Qt version from the 5.* branch.

  * `*`Qt 5.3.2 (MSVC 2013 - x86)
  * `*`Visual Studio 2013 compiler
  * QScintilla2 (for syntax highlighting in Javascript filename window)
  * Google Breakpad (to handle crash and show a nice-looking crash window and backup traces)

## Instructions

### Qt
You can find the 5.3.2 MSVC 2013 x86 version here: [http://download.qt-project.org/official_releases/qt/5.3/5.3.2/qt-opensource-windows-x86-msvc2013-5.3.2.exe](http://download.qt-project.org/official_releases/qt/5.3/5.3.2/qt-opensource-windows-x86-msvc2013-5.3.2.exe)

Just download and install.

### Compiler
You can use the free Visual Studio C++ Express version to compile (actually only the compiler is required). You can find it here: [https://www.visualstudio.com/downloads/download-visual-studio-vs#d-2013-express](https://www.visualstudio.com/downloads/download-visual-studio-vs#d-2013-express)

Just download and install.

### QScintilla
If you don't want to use QScintilla, edit the "Grabber.pro" file and comment the "CONFIG += use\_qscintilla" line (add a '#' sign at the beginning of the line).

Else, you can find it here: [http://www.riverbankcomputing.com/software/qscintilla/download](http://www.riverbankcomputing.com/software/qscintilla/download)

  1. Download
  1. Open the Qt command prompt (you can find it in the start menu)
  1. Add Visual Studio compiler to the path by typing "C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\vcvarsall.bat" (with quotes, else it will give you an error message on "C:\Program") in the prompt
  1. Browse to where you extracted QScintilla using the "cd" command (for example, "cd C:\Users\Bionus\Desktop\QScintilla-gpl-2.7.2"). If it's on another hard drive, use the "cd /D" command
  1. Type "cd Qt4Qt5" (without quotes)
  1. Type "qmake qscintilla.pro" (without quotes)
  1. Type "nmake" (without quotes)
  1. Type "nmake install" (without quotes)
  1. The dlls should now have been installed and the headers added to Qt

### Google Breakpad
If you don't want to use Google Breakpad, edit the "Grabber.pro" file and comment the "CONFIG += use\_breakpad" line (add a '#' sign at the beginning of the line).

If you want to use it, I won't explain here how to configure it to work with Qt. Beware that it's a real pain to have it work with Qt on Windows.

  1. Open "Grabber.pri"
  1. Edit the "BREAKPAD = D:/Programmation/C++/Qt/google-breakpad" line to match where you cloned Google Breakpad

# Fedora

```
sudo dnf install -y qt5-qtbase qt5-qtbase-devel qt5-qtmultimedia-devel qt5-qtscript-devel qscintilla-qt5-devel gcc-c++ --best
qmake-qt5 Grabber.pro
make
mv gui/Grabber release/Grabber
touch release/settings.ini
```
# Linux

## Dependancies

Bullets with '`*`' are mandatory, other are optional.

  * `*`Qt 5.3.2
  * `*`g++
  * QScintilla2 (for syntax highlighting in Javascript filename window)
  * Google Breakpad (to handle crash and show a nice-looking crash window and backup traces)

## Instructions

### Qt
You can find the 5.3.2 x86 version here: [http://download.qt-project.org/official_releases/qt/5.3/5.3.2/qt-opensource-linux-x86-5.3.2.run](http://download.qt-project.org/official_releases/qt/5.3/5.3.2/qt-opensource-linux-x86-5.3.2.run)

Just download and install.

### Compiler
You can use the g++ compiler to compile the program. If it's not already installed, the process may vary depending on your Linux distribution.

### QScintilla
If you don't want to use QScintilla, edit the "Grabber.pro" file and comment the "CONFIG += use\_qscintilla" line (add a '#' sign at the beginning of the line).

Else, you can find it here: [http://www.riverbankcomputing.com/software/qscintilla/download](http://www.riverbankcomputing.com/software/qscintilla/download)
  1. Download
  1. Open a terminal
  1. Browse to where you extracted QScintilla using the "cd" command (for example, "cd /home/Bionus/QScintilla-gpl-2.7.2").
  1. Type "cd Qt4Qt5" (without quotes)
  1. Type "qmake qscintilla.pro" (without quotes)
  1. Type "make" (without quotes)
  1. Type "make install" (without quotes)
  1. The shared libraries should now have been installed and the headers added to Qt

### Google Breakpad
If you don't want to use Google Breakpad, edit the "Grabber.pro" file and comment the "CONFIG += use\_breakpad" line (add a '#' sign at the beginning of the line.

If you want to use it, I won't explain here how to configure it to work with Qt, as it's a pretty complicated task.

  1. Open "Grabber.pri"
  1. Edit the "BREAKPAD = D:/Programmation/C++/Qt/google-breakpad" line to match where you cloned Google Breakpad

### Running

If you compile the program and run it as-is, it may say something like "no sources found". The program requires to have a few files located at a specific place to run. Since this location depends on your system (usually ~/.Grabber), you can also just make the program portable by putting the binary alongside the following files/folders, all found in the "release" folder :

* sites/
* languages/
* words.txt (not required, used for tag autocompletion)
* settings.ini (if it doesn't exist, create it using `touch settings.ini`

Another option would be to simply move the binary to the release folder after the compilation.

### All commands

```
sudo add-apt-repository --yes ppa:ubuntu-sdk-team/ppa
sudo apt-get update -qq
sudo apt-get install -qq qt5-qmake qtbase5-dev qtdeclarative5-dev qtscript5-dev qtmultimedia5-dev libpulse-dev
sudo apt-get install qt5-default qttools5-dev-tools
qmake Grabber.pro
make
mv gui/Grabber release/Grabber
touch release/settings.ini
```

# macOS

## Instructions

### Qt
1. Install Xcode (https://itunes.apple.com/us/app/xcode/id497799835?mt=12).
1. Open Terminal and run this code to install Homebrew, a package manager: ```ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```
1. `brew install qt5 --with-docs --with-developer --with-d-bus --with-mysql`.
1. Edit `~/.bash_profile` and add the following line: `export PATH="/usr/local/Cellar/qt5/5.5.0/bin"`. This is the default path to your QT installation. Be sure to update the version number.

### Compiler
You can use the g++ compiler to compile the program. If it's not already installed, you can easily do so using the Homebrew package manager.

1. `brew install gcc`

### QScintilla
If you don't want to use QScintilla, edit the `gui/gui.pro` file and comment the `CONFIG += use_qscintilla` line (add a `#` sign at the beginning of the line).

Else, you can find it here: [http://www.riverbankcomputing.com/software/qscintilla/download](http://www.riverbankcomputing.com/software/qscintilla/download)
  1. Download
  1. Open a terminal
  1. Browse to where you extracted QScintilla using the "cd" command (for example, `cd ~/downloads/QScintilla-gpl-2.7.2`).
  1. Type "cd Qt4Qt5" (without quotes)
  1. Type "qmake qscintilla.pro" (without quotes)
  1. Type "make" (without quotes)
  1. Type "make install" (without quotes)
  1. The shared libraries should now have been installed and the headers added to Qt

### Running

If you compile the program and run it as-is, it may say something like "no sources found". The program requires to have a few files located at a specific place to run. You can make the program portable by moving the following files/folders to `grabber.app/contents/MacOS/`. Each of these items can be found in the "release" folder:

* sites/
* languages/
* words.txt (not required, used for tag autocompletion)
* settings.ini (if it doesn't exist, create it using `touch settings.ini`

### All commands

```
appDir=release/Grabber.app/Contents/MacOS
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install qt5 --with-docs --with-developer --with-d-bus --with-mysql
brew install gcc
qmake Grabber.pro
make
mv gui/Grabber.app release
mv release/* $appDir
touch $appDir/settings.ini
```