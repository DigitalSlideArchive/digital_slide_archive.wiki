We are attempting to install Girder/DSA on a freshly provisioned machine running Ubuntu 14.04

I am running this line by line, I attached the SH file as well although this hasn't been fully vetted



    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
    echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list

    sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
    echo "deb https://apt.dockerproject.org/repo ubuntu-trusty main"  | sudo tee /etc/apt/sources.list.d/docker.list

    curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -

    sudo apt-get update
    sudo apt-get --force-yes -y upgrade   # dist-upgrade ?

#install dependencies
    sudo apt-get install --force-yes -y linux-image-extra-$(uname -r) apt-transport-https ca-certificates mongodb-org vim git python-dev libssl-dev memcached nodejs libffi-dev libmemcached-dev libxslt1-dev apparmor docker-engine
    sudo apt-get install --force-yes -y libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk libvips-tools libglib2.0-dev libjpeg-dev libxml2-dev libpng12-dev autoconf automake libtool pkg-config libcairo2-dev libgdk-pixbuf2.0-dev libxml2-dev libsqlite3-dev
    sudo apt-get install --force-yes -y pandoc pandoc-citeproc

    wget -O get-pip.py https://bootstrap.pypa.io/get-pip.py
    sudo python get-pip.py

    sudo service docker start
    ## I changed this to install to /var/local/dsa
    #main_path=$HOME
    main_path=/var/local/dsa
    sudo mkdir $main_path
    sudo chown $USER:$USER $main_path #in my case/beomces dgutman/dgutman
    GIRDER_VERSION=f6d29825c42295ca29e45a0f1164ffb070bc795c
    GIRDER_WORKER_VERSION=508693448f97d4b8ee229429c4db6a89e4aa0d58
    #TO DO:  How do we later upgrade/update to the latest versions of these packages
   

    girder_path=$main_path/girder
    mkdir $girder_path
    git clone https://github.com/girder/girder.git $girder_path && git -C $girder_path checkout $GIRDER_VERSION

    build_path=$main_path/build
    mkdir $build_path





    CACHE=$build_path CMAKE_VERSION=3.1.0 CMAKE_SHORT_VERSION=3.1 source $girder_path/scripts/install_cmake.sh
    cmake --version

    # There is an issue with the OpenJPEG library included with Ubuntu 14.04,
    # so install it from source.
    cd $build_path
    wget -O openjpeg-1.5.2.tar.gz https://github.com/uclouvain/openjpeg/archive/version.1.5.2.tar.gz
    tar -zxf openjpeg-1.5.2.tar.gz
    cd openjpeg-version.1.5.2
    cmake .
    make
    sudo make install
    sudo ldconfig
    cd $main_path

# Build libtiff so it will use our openjpeg
    cd $build_path
    wget http://download.osgeo.org/libtiff/tiff-4.0.3.tar.gz
    tar -zxf tiff-4.0.3.tar.gz
    cd tiff-4.0.3
    ./configure
    make
    sudo make install
    sudo ldconfig
    cd $main_path

# Build OpenSlide ourselves so that it will use our libtiff
    cd $build_path
    wget -O openslide-3.4.1.tar.gz https://github.com/openslide/openslide/archive/v3.4.1.tar.gz
    tar -zxf openslide-3.4.1.tar.gz
    cd openslide-3.4.1
    autoreconf -i
    ./configure
    make
    sudo make install
    sudo ldconfig
    cd $main_path

#set up girder workers
    girder_worker_path=$main_path/girder_worker
    git clone https://github.com/girder/girder_worker.git $girder_worker_path && git -C $girder_worker_path checkout $GIRDER_WORKER_VERSION

    cd $girder_path/plugins
    git clone https://github.com/DigitalSlideArchive/HistomicsTK.git && git -C HistomicsTK checkout b409ae609517157c61a5291d1e381e0211226a57
    git clone https://github.com/DigitalSlideArchive/large_image.git && git -C large_image checkout 6d8f97dc16edc9a9a3ee00f7a37beaa9cb452393
    git clone https://github.com/DigitalSlideArchive/digital_slide_archive.git && git -C digital_slide_archive checkout eebce0f92db990db394a2d2dd445d7cf019d9fda

    cp $girder_path/plugins/HistomicsTK/plugin_tests/data/girder_worker.cfg       $girder_worker_path/girder_worker/worker.local.cfg

   cd $main_path

#Install npm
   sudo npm install -g npm
   npm --version

#install conda/python dsitro
   wget -O $build_path/install_miniconda.sh https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
   bash $build_path/install_miniconda.sh -b -p $build_path/miniconda
#### VERY IMPORTANT NOTE/ERROR HERE
#installation finished.
#WARNING:
#    You currently have a PYTHONPATH environment variable set. This may cause
#    unexpected behavior when running the Python interpreter in Miniconda2.
#    For best results, please verify that your PYTHONPATH only points to
#    directories of packages that are compatible with the Python interpreter
#    in Miniconda2: /var/local/dsa/build/miniconda

   source $build_path/miniconda/bin/activate $build_path/miniconda
   conda update --yes --all
   conda config --add channels https://conda.binstar.org/cdeepakroy
   conda install --yes libgfortran==1.0 setuptools==19.4 --file $girder_path/plugins/HistomicsTK/requirements_c_conda.txt

   pip install --user -U setuptools==19.4

   pip install --user -U pip virtualenv

   pip install --user numpy==1.10.2  # needed because libtiff doesn't install correctly without it.  This ensures we have the same version for libtiff as for the project.

   cd $girder_path
   pip install --user -U -r requirements.txt -r requirements-dev.txt -e .[plugins]
   pip install --user -U -r plugins/large_image/requirements.txt
   pip install --user -U -r plugins/digital_slide_archive/requirements.txt
   pip install --user -U -r plugins/HistomicsTK/requirements.txt -r plugins/HistomicsTK/requirements_dev.txt -r plugins/HistomicsTK/requirements_c.txt
   pip install --user -U -r $girder_worker_path/requirements.txt -r $girder_worker_path/girder_worker/plugins/girder_io/requirements.txt

python -c "import openslide;print openslide.__version__"

npm prune

npm install


# This stuff should be put in a screen session or nohup

##going to do this ins a screen, so need to redo declartions so it works

screen
    main_path=/var/local/dsa
    girder_path=$main_path/girder
    build_path=$main_path/build
    girder_worker_path=$main_path/girder_worker


source $build_path/miniconda/bin/activate $build_path/miniconda
cd $girder_worker_path
python -m girder_worker  ### or could use a & if not in a screen

# Run girder
## Need to add the user running girder to the docker group
sudo usermod -aG docker $USER
cd $girder_path
python -m girder 

# Create user(s)
# Turn on plugins
# Create assetstores
