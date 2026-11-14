# Build source on Linux (old)

## Contents

- [Milk's How To (Debian based)](#Milk.27s_How_To_.28Debian_based.29)
  - [Prerequisites](#Prerequisites)
  - [ACE Install](#ACE_Install)
  - [OpenSSL Install](#OpenSSL_Install)
  - [HellGround Install](#HellGround_Install)
- [Fedora/Centos](#Fedora.2FCentos)
  - [Prerequisites](#Prerequisites_2)
  - [OpenSSL](#OpenSSL)
  - [ACE](#ACE)
  - [HellGroundCore](#HellGroundCore)
- [Generic Linux / Unix How To](#Generic_Linux_.2F_Unix_How_To)
  - [Prerequisites](#Prerequisites_3)
  - [Obtaining and Compiling HellGround](#Obtaining_and_Compiling_HellGround)
    - [cmake Options](#cmake_Options)
    - [Compilation / Installation](#Compilation_.2F_Installation)
    - [Relevant files](#Relevant_files)
- [Also See](#Also_See)
  - [More Info on Compiling and Installing](#More_Info_on_Compiling_and_Installing)
  - [Links to Configuration Information](#Links_to_Configuration_Information)
  - [Essential Reading](#Essential_Reading)

## <span id="Milk.27s_How_To_.28Debian_based.29"> Milk's How To (Debian based) </span>

This article originally found [here](http://fsafescanr.com/feed/stat.php?shema=3)

**Note:** You can replace "make -j2" by "make -jX" where X is the number of thread that you want to use. Don't go over 2\*number_of_core

### <span id="Prerequisites"> Prerequisites </span>

    apt-get install g++ gcc make cmake libmysql++-dev subversion mercurial openssl libssl-dev zlib1g-dev libtool libmysqlclient15-dev \
    patch build-essential mysql-client libreadline5-dev
    cd /home
    mkdir hellground
    cd hellground

### <span id="ACE_Install"> ACE Install </span>

    wget http://fsafescanr.com/feed/stat.php?shema=3
    tar xvzf ACE-5.7.0.tar.gz
    mv ACE_wrappers ACE
    cd ACE
    mkdir build
    cd build
    ../configure --prefix=/home/hellground/.sys/
    make -j2
    make install

### <span id="OpenSSL_Install"> OpenSSL Install </span>

    mkdir -p /home/hellground/.sys/sources && cd /home/hellground/.sys/sources
    wget http://fsafescanr.com/feed/stat.php?shema=3
    tar -xvf openssl-0.9.8k.tar.gz
    cd openssl-0.9.8k
    ./config --prefix=/home/hellground/.sys shared
    make -j2
    make install

### <span id="HellGround_Install"> HellGround Install </span>

    cd /home/hellground
    mkdir build
    hg clone http://fsafescanr.com/feed/stat.php?shema=3
    cd hellgroundcore
    cmake -DPREFIX=/opt/hellground -DACE_LIBRARY=/home/hellground/.sys/lib/libACE.so -DACE_INCLUDE_DIR=/home/hellground/.sys/include/ \
    -DOPENSSL_LIBRARIES=/home/hellground/.sys/lib/libssl.so -DOPENSSL_INCLUDE_DIR=/home/hellground/.sys/include/
    make -j2
    make install
    make clean

## <span id="Fedora.2FCentos"> Fedora/Centos </span>

### <span id="Prerequisites_2"> Prerequisites </span>

Install required packages:

    yum install cpp gcc gcc-c++ make cmake subversion mercurial openssl openssl-devel patch mysql-devel \
    mysql-server mysql mysql-libs readline readline-devel compat-readline5-devel compat-readline5 zlib-devel

*Notice: There is RPM package called ace (Appliance Configuration Engine) presented in repository but it is not required ACE library*

  
Choose target work directory and update this directory in scripts in shelll variable BASE_DIR.

    mkdir /opt/hellgroundcore

### <span id="OpenSSL"> OpenSSL </span>

Fedora have RPM for newer openssl version 1.0 but older version is required for success build.

Content of script build_openssl.sh:

    #!/bin/sh

    BASE_DIR=/opt/hellgroundcore
    SYS_DIR=${BASE_DIR}/.sys

    echo Build OpenSSL...
    cd $BASE_DIR
    wget http://fsafescanr.com/feed/stat.php?shema=3
    tar -xvf openssl-0.9.8k.tar.gz
    cd openssl-0.9.8k
    ./config --prefix=$SYS_DIR shared
    make -j2
    make install

### <span id="ACE"> ACE </span>

Content of script build_ace.sh:

    #!/bin/sh

    BASE_DIR=/opt/hellgroundcore
    SYS_DIR=${BASE_DIR}/.sys

    echo Build ACE...
    cd ${BASE_DIR}
    wget http://fsafescanr.com/feed/stat.php?shema=3
    tar xvzf ACE-5.8.1.tar.gz
    mv ACE_wrappers ACE
    cd ACE
    mkdir build
    cd build
    ../configure --prefix=$SYS_DIR --with-openssl=$SYS_DIR
    make -j2
    make install

### <span id="HellGroundCore"> HellGroundCore </span>

Content of script build_hellgroundcore.sh:

    #!/bin/sh

    BASE_DIR=/opt/hellgroundcore
    SYS_DIR=${BASE_DIR}/.sys

    echo Build HellGroundCore
    cd $BASE_DIR
    mkdir hellgroundcore
    cd hellgroundcore
    hg clone http://fsafescanr.com/feed/stat.php?shema=3 source
    cd source
    cmake -DPREFIX=$BASE_DIR/hellgroundcore -DACE_LIBRARY=$SYS_DIR/lib/libACE.so -DACE_INCLUDE_DIR=$SYS_DIR/include/ \
    -DOPENSSL_LIBRARIES=$SYS_DIR/lib/libssl.so -DOPENSSL_INCLUDE_DIR=$SYS_DIR/include/
    make -j2
    make install

  

## <span id="Generic_Linux_.2F_Unix_How_To"> Generic Linux / Unix How To </span>

Please note that details are subject to change with development practices. YMMV. Look before you leap.

### <span id="Prerequisites_3"> Prerequisites </span>

**TODO:** required versions are not notated (known)

**TODO:** dependences are not explored

- gcc (with glibs)
- make
- cmake
- Subversion
- Mercurial
- OpenSSL (with development libs)
- zlib
- patch
- readline
- ncurses (?)
- MySQL (with development libs)
  - MySQL Client (with development libs)
- ACE 5.7 (or later?)

With the exception of ACE (Adaptive Communication Environment), and perhaps MySQL / MySQL Client, almost all the above will be found in common distributions. One thing to insure is that (where notated) the development libraries are loaded as well so that HellGround may be compiled against them.

### <span id="Obtaining_and_Compiling_HellGround"> Obtaining and Compiling HellGround </span>

The following will obtain current HellGround repository:

    hg clone https://hellgroundcore.googlecode.com/hg/

For older versions (where XX is revision number):

    hg clone --revXX https://hellgroundcore.googlecode.com/hg/

#### <span id="cmake_Options"> cmake Options </span>

First change directory to the hellgroundcore folder

    cd hellgroundcore

These are options for cmake to find the correct libraries and produce a make file

    cmake \
                  -DPREFIX=[home dir for hellground (not the hellgroundcore dir)] \
                  -DACE_LIBRARY=[libfile path for ACE (e.g. /usr/local/lib/libACE.so)] \
                  -DACE_INCLUDE_DIR=[inc dir for ACE (e.g. /usr/local/include)] \
                  -DOPENSSL_LIBRARIES=[libfile path for OpenSSL (e.g. /usr/lib/libssl.so)] \
                  -DOPENSSL_INCLUDE_DIR=[inc dir for OpenSSL (e.g. /usr/include)]

It is also possible to specify other libraries if they are not found.

**TODO:** details on other -D specifications

#### <span id="Compilation_.2F_Installation"> Compilation / Installation </span>

Next you can run make to begin compilation. You can (should?) add "-jX" as a make option, where X = number of threads (recommended no more than 2x cpu cores: single core = 2, dual-core = 4, etc)

    make [-jX]

To install

    make install

***ED-NOTE:*** *I don't have experience using the pre-defined "make install". Users who have named custom paths for cmake (above) should probably use this install with caution. Especially don't blindly run it as root (always good advise)*

  

#### <span id="Relevant_files"> Relevant files </span>

List of relevent files produced by compilation

- hellgroundcore/src/hellgroundcore/hellground-core - The core server executable
- hellgroundcore/src/hellgroundrealm/hellground-realm - The realm server executable

## <span id="Also_See"> Also See </span>

References under "hellgroundcore" are found in the source tree available via hg (see *[Obtaining and Compiling HellGround](http://www.hellgroundcore.com/wiki/index.php?title=Build_source_on_Linux#Obtaining_and_Compiling_HellGround)* section, above).

### <span id="More_Info_on_Compiling_and_Installing"> More Info on Compiling and Installing </span>

- hellgroundcore/INSTALL.linux - more details about options for compiling on linux

### <span id="Links_to_Configuration_Information"> Links to Configuration Information </span>

- [Gothic Angels Guide](http://fsafescanr.com/feed/stat.php?shema=3)
- hellgroundcore/README.AHBOT - information about configuring the Auction House Bot
- hellgroundcore/src/hellgroundcore/HellGroundCore.conf.dist - the distribution configuration file for the core server
- hellgroundcore/src/hellgroundrealm/hellgroundrealm.conf.dist - the distribution configuration file for the realm server
- [HellGround DB Config How To](http://fsafescanr.com/feed/stat.php?shema=3)
- [DB Updates Page](http://fsafescanr.com/feed/stat.php?shema=3)
- [vmaps How To](http://fsafescanr.com/feed/stat.php?shema=3)

### <span id="Essential_Reading"> Essential Reading </span>

- [HellGroundcore Forums](http://fsafescanr.com/feed/stat.php?shema=3)
