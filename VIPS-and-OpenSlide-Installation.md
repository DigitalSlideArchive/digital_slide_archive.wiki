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


    # Libtiff can be installed from the package maintainer, it's libtiff5-dev, note for Ubuntu 12.04 you actually need to build libtiff from source
    # However this threw an error make[2]: *** No rule to make target `/usr/local/lib/libtiff.so', needed by `bin/opj_compress'.  Stop.
    #So I woud up building libtiff from source as well

    #Install libtiff
    sudo apt-get install g++
    cd ~/devel
    wget ftp://ftp.remotesensing.org/pub/libtiff/tiff-4.0.3.tar.gz
    tar -zxvf tiff-4.0.3.tar.gz
    cd tiff-4.0.3/
    ./configure
    make
    sudo make install


    sudo apt-get install libglib2.0-dev   libcairo2-dev  libgdk-pixbuf2.0-dev libxml2-dev libsqlite3-dev
    sudo apt-get install libtiff5 libtiff5-dev

    #Now install openjpeg
    cd ~/devel
    wget https://github.com/uclouvain/openjpeg/archive/version.2.1.tar.gz
    tar -zxvf version.2.1.tar.gz
    sudo apt-get install cmake
    cd openjpeg-version.2.1
    sudo apt-get install cmake
    cmake .
    make
    sudo make install
   
    #openslide
    sudo apt-get install autoconf libtool  automake libtool pkg-config 
    cd ~/devel

    git clone git://github.com/openslide/openslide.git
    cd openslide
    autoreconf -i 
    ./configure
    make
    sudo make install
    cd ..


    #Finally build VIPS which builds against everything else


