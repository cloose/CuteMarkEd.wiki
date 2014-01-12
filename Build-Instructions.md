## Get the sources

Clone the CuteMarkEd repository including all submodules

    git clone --recursive https://github.com/cloose/CuteMarkEd.git

or

    git clone https://github.com/cloose/CuteMarkEd.git
    cd CuteMarkEd
    git submodule init 
    git submodule update

## Ubuntu

Tested with Ubuntu 12.04 LTS.
Tested with ArchLinux.

### Install dependencies

    sudo add-apt-repository -y ppa:canonical-qt5-edgers/qt5-proper # for Qt5
    sudo add-apt-repository -y ppa:ubuntu-sdk-team/ppa # for Qt5
    sudo apt-get update
    sudo apt-get install -qq ubuntu-sdk libc6:i386 libgstreamer-plugins-base0.10 libgstreamer-plugins-base0.10-dev 

### Generate translations

    lrelease app/translations/cutemarked_de.ts -qm app/translations/cutemarked_de.qm
    lrelease app/translations/cutemarked_cs.ts -qm app/translations/cutemarked_cs.qm

### Compile

We need to also compile the discount project because Ubuntu has only packages for version 2.1.5 at the moment.

    pushd .
    cd discount && ./configure.sh && make && sudo make install ;
    popd
    qmake CuteMarkEd.pro
    make

In case of develop branch, the discount has moved to 3rdparty, so the cd command has to be changed.