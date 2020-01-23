## Raspbian GNU/Linux 10 (buster) on Raspberry Pi 4 Model B:

These instruction assume the latest (September 2019) version of Raspbian is installed, available for download from: https://www.raspberrypi.org/downloads/raspbian/.  The image "Raspbian Buster with Desktop" includes many of the necessary build tools (GCC, Git, etc.) as part of the base install.  In fact, you can completely compile and run Radiative3D with just that.  (However, for the data processing and visualization tools, additional installs are detailed here.)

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