## Dependencies

* __maven__

Install the dependencies using the following command:

    $ sudo apt-get install maven

## Installation

Download Fiji

    wget http://jenkins.imagej.net/job/Stable-Fiji/lastSuccessfulBuild/artifact/fiji-linux64.tar.gz

Extract Fiji

    tar -vxf fiji-linux64.tar.gz

Clone Elphel-ImageJ plugins
    
    git clone https://github.com/FoxelSA/imagej-elphel

Cd into Elphel-ImageJ plugin directory
    
    cd imagej-elphel

Build plugin

    mvn package

Install built plugin

    cp target/imagej-elphel-*.jar ../Fiji.app/plugins

## Additional notes

Now you can move the __Fiji.app__ folder anywhere, the ImageJ binary executable are located in __Fiji.app/ImageJ-linux64__