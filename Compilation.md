# Introduction

Tired of waiting for the next update? Want to get the latest developer version? Want to help on the program's development? You'll have to compile the program yourself.


# Windows

## Dependencies

Bullets with '`*`' are mandatory, other are optional. Note that the compiler I use is MSVC 2015. You can use MinGW or a more recent version of MSVC if it works for you. However know that this is the one I use to push releases and updates. You can also theoretically replace Qt 5.7.0 by any Qt version from the 5.* branch.

  * `*`Qt 5.7.0 (MSVC 2015 - x86)
  * `*`Visual Studio 2015 compiler
  * `*`CMake 2.8.12 or above
  * QScintilla2 (for syntax highlighting in JavaScript filename window)
  * Google Breakpad (to handle crash and show a nice-looking crash window and backup traces)

## Instructions

### Qt
You can find the 5.7.0 MSVC 2015 x86 version here: [http://download.qt-project.org/official_releases/qt/5.7/5.7.0/qt-opensource-windows-x86-msvc2015-5.7.0.exe](http://download.qt-project.org/official_releases/qt/5.7/5.7.0/qt-opensource-windows-x86-msvc2015-5.7.0.exe)

Just download and install.

### Compiler
You can use the free Visual Studio Community version to compile (actually only the compiler is required). You can find it here: [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)

Just download and install.

### QScintilla
If you don't want to use QScintilla, edit the "gui/CMakeLists.pro" file and change the line `set(USE_QSCINTILLA 1)` into `set(USE_QSCINTILLA 0)`.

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
If you don't want to use Google Breakpad, edit the "gui/CMakeLists.pro" file and change the line `set(USE_BREAKPAD 1)` into `set(USE_BREAKPAD 0)`.

If you want to use it, I won't explain here how to configure it to work with Qt. Beware that it's a real pain to have it work with Qt on Windows.

  1. Open "gui/CMakeLists.pro"
  1. Edit the `set(BREAKPAD "D:/bin/google-breakpad")` line to match where you cloned Google Breakpad

# Fedora

```bash
sudo dnf install -y qt5-qtbase qt5-qtbase-devel qt5-qtmultimedia-devel qt5-qtscript-devel qscintilla-qt5-devel cmake gcc-c++ --best
mkdir build
cd build
cmake ..
make
cd ..
mv build/gui/gui release/Grabber
touch release/settings.ini
```
# Linux

## Dependencies

Bullets with '`*`' are mandatory, other are optional.

  * `*`Qt 5.7.0
  * `*`g++
  * `*`CMake 2.8.12 or above
  * QScintilla2 (for syntax highlighting in JavaScript filename window)
  * Google Breakpad (to handle crash and show a nice-looking crash window and backup traces)

## Instructions

### Qt
You can find the 5.7.0 x64 version here: [https://download.qt.io/official_releases/qt/5.7/5.7.0/qt-opensource-linux-x64-5.7.0.run](https://download.qt.io/official_releases/qt/5.7/5.7.0/qt-opensource-linux-x64-5.7.0.run)

Just download and install.

### Compiler
You can use the g++ compiler to compile the program. If it's not already installed, the process may vary depending on your Linux distribution.

### QScintilla
If you don't want to use QScintilla, edit the "gui/CMakeLists.pro" file and change the line `set(USE_QSCINTILLA 1)` into `set(USE_QSCINTILLA 0)`.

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
If you don't want to use Google Breakpad, edit the "gui/CMakeLists.pro" file and change the line `set(USE_BREAKPAD 1)` into `set(USE_BREAKPAD 0)`.

If you want to use it, I won't explain here how to configure it to work with Qt, as it's a pretty complicated task.

  1. Open "gui/CMakeLists.pro"
  1. Edit the `set(BREAKPAD "D:/bin/google-breakpad")` line to match where you cloned Google Breakpad

### Running

If you compile the program and run it as-is, it may say something like "no sources found". The program requires to have a few files located at a specific place to run. Since this location depends on your system (usually ~/.Grabber), you can also just make the program portable by putting the binary alongside the following files/folders, all found in the "release" folder :

* sites/
* languages/
* words.txt (not required, used for tag autocompletion)
* settings.ini (if it doesn't exist, create it using `touch settings.ini`

Another option would be to simply move the binary to the release folder after the compilation.

### All commands

```bash
add-apt-repository --yes "ppa:ubuntu-sdk-team/ppa"
apt-get update -qq
apt-get install -qq "qt5-qmake" "qtbase5-dev" "qtdeclarative5-dev" "qtscript5-dev" "qtmultimedia5-dev" "libpulse-dev" "qt5-default" "qttools5-dev-tools"
apt-get install -qq "g++"

mkdir build
cd build
cmake ..
make
cd ..

mv "build/gui/gui" "release/Grabber"
touch release/settings.ini
```

# Raspberry Pi (Raspbian)

## Preparations
This Tutorial was written for the Raspberry Pi 3 Model B using the desktop-version of Raspbian released on 2017-06-21. It should work with the Raspberry Pi 2 as well, but not with Raspberry Pi 1.
First you should set memory-split to 16MB in _raspi-config_. You only need to do this for the compilation and can switch back to the old values, if you want to do that.

## Install the required packages
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install -qq qt5-qmake qtbase5-dev qtdeclarative5-dev qtscript5-dev qtmultimedia5-dev libpulse-dev qt5-default qttools5-dev-tools cmake libssl-dev sqlite3 libqt5sql5-sqlite

## Download files
    git clone https://github.com/Bionus/imgbrd-grabber.git --single-branch -b develop

## Adjusting some files
We have to modify the _CMakeLists.txt_, because there is no precompiled version of the Qt-package, that includes QtLinguistTools

    cd imgbrd-grabber
    pico CMakeLists.txt
Search for the folling 4 lines near the end of the file and comment them out

    #add_subdirectory(tests)
    #add_subdirectory(CrashReporter)

    #add_subdirectory(languages)
    #add_custom_target(translations DEPENDS General_translations CrashReporter_translations)

Finally the compilation

    mkdir build
    cd build
    cmake ..
    make -j4

Compilation should take less than 4 minutes. You can move the compiled files into the correct directory with

    mv /home/pi/imgbrd-grabber/build/cli/Grabber-cli /home/pi/imgbrd-grabber/release/cli
    mv /home/pi/imgbrd-grabber/build/gui/Grabber /home/pi/imgbrd-grabber/release/gui
    touch /home/pi/imgbrd-grabber/release/settings.ini

You can now run your program from _/home/pi/imgbrd-grabber/release_.

If you want to use the database-support of grabber, install one or all of these packages.

    sudo apt-get install libqt5sql5-mysql
    sudo apt-get install libqt5sql5-odbc
    sudo apt-get install libqt5sql5-psql

# macOS

## Instructions

### Qt
1. Install Xcode (https://itunes.apple.com/us/app/xcode/id497799835?mt=12).
1. Open Terminal and run this code to install Homebrew, a package manager:

    ```bash
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

1. Install QT5 with brew.

    ```bash
    brew install qt5
    ```

1. Edit `~/.bash_profile` and add the following line: 

    ```bash
    export PATH="/usr/local/Cellar/qt5/5.7.0/bin"
    ```
    This is the default path to your QT installation. **Be sure to update the version number or it won't work!**

### Compiler
You can use the g++ compiler to compile the program. If it's not already installed, you can easily do so using the Homebrew package manager.

1. `brew install gcc`

### Running

If you compile the program and run it as-is, it may say something like "no sources found". The program requires to have a few files located at a specific place to run. You can make the program portable by moving the following files/folders to `Grabber.app/contents/MacOS/`. Each of these items can be found in the "release" folder:

* sites/
* languages/
* words.txt (not required, used for tag autocompletion)
* settings.ini (if it doesn't exist, create it using `touch settings.ini`

### All commands

```bash
appDir=./gui/build/release/Grabber.app/Contents/MacOS
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install qt5
brew install gcc
brew install cmake

mkdir build
cd build
cmake ..
make
cd ..

mv build/gui/gui.app release/Grabber.app
cp -r ./release/* $appDir
touch $appDir/settings.ini
```