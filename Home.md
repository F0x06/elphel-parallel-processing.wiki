## Overview

Elphel camera array images post processing using GNU parallel

## Dependencies

elphel-parallel-processing has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __enblend__
* __parallel__
* __imagemagick__
* __realpath__
* __Elphel ImageJ Plugins__

Install the dependencies using the following command:

    $ sudo apt-get install enblend parallel imagemagick realpath

## Installation

First follow this guite to set-up Elphel ImageJ plugins

[__ImageJ and Elphel plugins installation__](https://github.com/F0x06/elphel-parallel-processing/wiki/ImageJ-and-Elphel-plugins-installation)

<br>Clone the repository using the following command:

    $ git clone --recursive https://github.com/F0x06/elphel-parallel-processing.git

Cd to cloned repository

    cd elphel-parallel-processing

Install elphel-parallel-processing

    sudo make install

Cd into your home directory

    cd ~/

Add ~/bin to your PATH environement variable

    echo -e "export PATH=$(pwd)/bin:\$PATH\n$(cat ~/.bashrc)" > ~/.bashrc

Reload your .bashrc

    . .bashrc

## Usage

[Post Processing](https://github.com/F0x06/elphel-parallel-processing/wiki/Post-processing)
<br>[Stitching](https://github.com/F0x06/elphel-parallel-processing/wiki/Stitching)