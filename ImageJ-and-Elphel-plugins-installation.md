## Installation

Download Fiji

    wget wget http://fiji.sc/downloads/Life-Line/fiji-linux64-20140602.tar.gz

Extract Fiji

    tar -vxf fiji-linux64-20140602.tar.gz

Cd into Fiji plugins directory

    cd Fiji.app/plugins

Clone Elphel-ImageJ plugins
    
    git clone https://github.com/F0x06/imagej-elphel.git Elphel

Build Eyesis_Corrections plugin (don't carry about missing configuration XML error)

    ../ImageJ-linux64 --headless --compile-and-run Elphel/Eyesis_Correction.java

Cd into Fiji directory

    cd ..

Create a symlink of ImageJ-linux64 in /usr/local/bin

    sudo ln -s $(pwd)/ImageJ-linux64 /usr/local/bin/ImageJ-linux64

## Additional notes

Now you can move the __Fiji.app__ folder anywhere, the ImageJ binary executable are located in __Fiji.app/ImageJ-linux64__
<br>You may also need to add the ImageJ-linux64 binary into your __PATH__ environement variable 