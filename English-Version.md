## movies2anki

Convert movies with subtitles to watch them with Anki. The movie will be splitted into separate scenes/phrases. I found it useful for improving my listening skills.

Inspired by subs2srs.

## Installation

Require Python 2.7, FFmpeg, Qt and PySide.

#### Windows

https://github.com/kelciour/movies2anki/releases

#### Linux

Instruction for Ubuntu 14.04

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

* Launching movies2anki

Download archive with movies2anki.py from [https://github.com/kelciour/movies2anki/archive/master.zip](https://github.com/kelciour/movies2anki/archive/master.zip), open Terminal (Ctrl+T)

```shell
python movies2anki.py
```

#### MacOS

## Usage