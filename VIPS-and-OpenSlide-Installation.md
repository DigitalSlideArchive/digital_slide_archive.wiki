These are instructions to build /install VIPS, and openslide on an Ubuntu 14.04 LTS system


#Dependencies

This may be overkill, but I built zlib, and jpeg from source



Note: <This will need to be updated on a clean installation>

    ###ZLIB
    sudo apt-get install make
    mkdir devel
    cd devel
    wget http://zlib.net/zlib-1.2.8.tar.gz
    tar -zxvf zlib-1.2.8.tar.gz
    cd zlib-1.2.8
    ./configure
    make
    sudo make install
