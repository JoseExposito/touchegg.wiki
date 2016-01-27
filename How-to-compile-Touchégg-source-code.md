Compiling the source code is very simple, just follow these three steps:

**1)** Clone the source code:
```console
$ git clone https://github.com/JoseExposito/touchegg.git
```

**2)** Install Touchégg dependencies. In Ubuntu 11.10 Oneiric Ocelot or more and recent open a terminal and type:
```console
$ sudo apt-get build-dep touchegg
```
  If your are using a previous Ubuntu version or other distro these are the required packages:
```console
$ sudo apt-get install build-essential libqt4-dev utouch libgeis-dev libx11-6 libxtst-dev
```

**3)** Compile and install Touchégg:
```console
$ qmake
$ make
$ sudo make install
```