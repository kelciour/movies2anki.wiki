##  movies2anki

Convert movies with subtitles to watch them with Anki. The movie will be splitted into separate scenes/phrases. I found it is useful for improving my listening skills and handy for watching foreign movies on my phone.

Inspired by subs2srs.

## Interface

<img src="https://dl.dropboxusercontent.com/u/58886000/GitHub/movies2anki.png" width="775" height="499">

## Usage

1. Install Anki

http://ankisrs.net/

2. Download movies2anki and install dependencies (for Linux and MaxOS)

See the Download section below.

3. Import movies2anki card template into Anki

Open Anki -> go to the File menu -> Import -> Open movies2anki-sample.apkg

4. Use movies2anki to generate cards

5. Import into Anki

* Open Anki
* Menu File -> Import -> Open generated .tsv file
* In the Import dialogue select:
  * Type - "movies2anki"
  * Deck
  * "Fields separated by: Tab"
  * Import even if existing note has same first field
  * Allow HTML in fields
* Click "Import"

* Copy all files from .media folder into collection.media folder [http://ankisrs.net/docs/manual.html#files](test)

https://www.youtube.com/watch?v=Uu9oT5z08Is

## Download

Latest version available here - https://github.com/kelciour/movies2anki/releases

For Linux & MaxOS users: Python 2.7, FFmpeg, Qt and PySide id required to run movies2anki.

**Instruction for Ubuntu 14.04**

* Installing Python 2.7

Nothing to do. Python 2.7 is already installed.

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

* Python 2.7 probably is already installed.
* FFmpeg - https://www.ffmpeg.org/download.html
* Qt and PySide - http://pyside.readthedocs.org/en/latest/installing/macosx.html

#### Card Example

**Front side**

<img src="https://dl.dropboxusercontent.com/u/58886000/GitHub/front.png" width="642" height="656">

**Back side**

<img src="https://dl.dropboxusercontent.com/u/58886000/GitHub/back.png" width="642" height="656">