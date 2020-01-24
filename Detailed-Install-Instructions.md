## Raspbian GNU/Linux 10 (buster) on Raspberry Pi 4 Model B:

#### If Raspbian installed with the "Raspbian Buster with Desktop" image from https://www.raspberrypi.org/downloads/raspbian/:

Many of the necessary build tools (GCC, Git, etc.) are already installed as part of the base image.  In fact, you can completely compile and run Radiative3D with just that.  Even some of the visualization tools (e.g. `ffmpeg`) are already installed.  However, a few additional dependencies for output post-processing and visualization still need to be installed:

```
$ sudo apt-get install octave
$ sudo apt-get install texlive-extra-utils  # Gets pdfcrop
```

### Build process:

```
$ git clone https://github.com/christophersanborn/Radiative3D.git
$ cd Radiative3D
$ make
```