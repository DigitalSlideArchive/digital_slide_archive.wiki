These are instructions to build /install VIPS, and openslide on an Ubuntu 14.04 LTS system


#Dependencies

This may be overkill, but I built zlib, and jpeg from source



Note: <This will need to be updated on a clean installation>

#Install ZLIB

    sudo apt-get install make
    mkdir devel
    cd devel
    wget http://zlib.net/zlib-1.2.8.tar.gz
    tar -zxvf zlib-1.2.8.tar.gz
    cd zlib-1.2.8
    ./configure
    make
    sudo make install

#Install Jpeg9a

    cd ~/devel
    wget http://www.ijg.org/files/jpegsrc.v9a.tar.gz
    tar -zxvf jpegsrc.v9a.tar.gz
    cd jpeg-9a
    ./configure
    make
    sudo make install

#Installing Openjpg 9.a

    cd ~/devel
    wget https://github.com/uclouvain/openjpeg/archive/version.2.1.tar.gz
    tar -zxvf version.2.1.tar.gz
    sudo apt-get install cmake
    cd openjpeg-version.2.1
    sudo apt-get install cmake
    cmake .
    make
    sudo make install
    sudo ldconfig
   

##Please Note, you must follow this install order, or libtiff doesn't get the proper libraries and so won't decode certain JPEG formats

# Installing Libtiff
Note: In theory, this can be installed from the package maintainer, it's libtiff5-dev, although for Ubuntu 12.04 you actually need to build libtiff from source
However this threw an:
_error make[2]: *** No rule to make target `/usr/local/lib/libtiff.so', needed by `bin/opj_compress'.  Stop._
So I build it from source

    sudo apt-get install libglib2.0-dev   libcairo2-dev  libgdk-pixbuf2.0-dev libxml2-dev libsqlite3-dev
    sudo apt-get install libtiff5 libtiff5-dev


    sudo apt-get install g++
    cd ~/devel
    wget ftp://ftp.remotesensing.org/pub/libtiff/tiff-4.0.3.tar.gz
    tar -zxvf tiff-4.0.3.tar.gz
    cd tiff-4.0.3/
##    ./configure

./configure --with-jpeg-include-dir=/usr/local/include/ --with-jpeg-lib-dir=/usr/local/lib/
    make
    sudo make install
    sudo ldconfig

# Installing OpenSlide

    sudo apt-get install autoconf libtool  automake libtool pkg-config 
    cd ~/devel

    wget -O openslide-3.4.1.tar.gz https://github.com/openslide/openslide/archive/v3.4.1.tar.gz
    tar -zxf openslide-3.4.1.tar.gz
    cd openslide-3.4.1
    autoreconf -i
    ./configure
    make
    sudo make install
    sudo ldconfig
    cd ..


#VIPS
...finally build VIPS which builds against everything else
I am posting instructions for both 7.42 and also 8.1, as this feature is key for our use case:
Rewritten TIFF pyramid creator

The libvips TIFF pyramid code was very old and crusty, and based on tiles. The fancy strip-based pyramid code from dzsave has been reworked and patched into the TIFF writer, and it's now 3x to 4x faster. 

 
    wget http://www.vips.ecs.soton.ac.uk/supported/7.42/vips-7.42.3.tar.gz
    tar xvzf vips-7.42.3.tar.gz
    cd vips-7.42.3
    ./configure
    make 
    sudo make install
    cd ..
 
    ###########OR PREFERRED

    cd ~/devel
    wget http://www.vips.ecs.soton.ac.uk/supported/8.1/vips-8.1.1.tar.gz
    tar -zxvf vips-8.1.1.tar.gz
    cd vips-8.1.1
    ./configure
    make
    sudo make install


    ##These dependencies were installed , but the current system is not a fresh install so not all of these may be necessary
    #  sudo apt-get install build-essential pkg-config glib2.0-dev libxml2-dev gobject-introspection python-gi-dev libgirepository1.0-dev
    #sudo apt-get install libtiff5-dev libjpeg-turbo8-dev libgsf-1-dev


To Do:  
Need to look into the vips8 python overrides and see what benefits this would have
From build instuctions for VIPS:
   build vips7 Python binding:             yes
   install vips8 Python overrides:         no
   (requires pygobject-3.12.0 or later)

