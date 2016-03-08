##  movies2anki

Convert movies with subtitles to watch them with Anki. The movie will be splitted into separate scenes/phrases. I found it is useful for improving my listening skills and handy for watching foreign movies on my phone.

Inspired by subs2srs.

## Installation

#### Windows

Latest binaries available here - https://github.com/kelciour/movies2anki/releases

#### Linux

**Instruction for Ubuntu 14.04**

* Installing FFmpeg

```shell
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install ffmpeg
```

* Installing Qt & PySide

```shell
sudo apt-get install build-essential git cmake libqt4-dev libphonon-dev python2.7-dev libxml2-dev libxslt1-dev qtmobility-dev libqtwebkit-dev python-pip
sudo pip install pyside
```

#### MacOS

movies2anki requres Python 2.7, FFmpeg, Qt and PySide.

* Python 2.7 probably is already preinstalled. If not - https://www.python.org
* FFmpeg - https://www.ffmpeg.org/download.html
* Qt and PySide - http://pyside.readthedocs.org/en/latest/installing/macosx.html

## Usage