## Dependencies

* __maven__

Install the dependencies using the following command:

    sudo apt-get install maven

## Installation

Download Fiji

    wget wget http://fiji.sc/downloads/Life-Line/fiji-linux64-20140602.tar.gz

Extract Fiji

    tar -vxf fiji-linux64.tar.gz

Clone Elphel-ImageJ plugins
    
    git clone https://github.com/F0x06/imagej-elphel.git Elphel

Cd into Elphel-ImageJ plugin directory
    
    cd Elphel

Build plugin

    mvn package

Install built plugin

    cp target/imagej-elphel-*.jar ../Fiji.app/plugins

## Additional notes

Now you can move the __Fiji.app__ folder anywhere, the ImageJ binary executable are located in __Fiji.app/ImageJ-linux64__