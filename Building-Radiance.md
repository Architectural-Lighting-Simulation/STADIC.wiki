## Ubuntu 14.04, radiance-online.org complete tarball

    sudo apt-get install -y csh
    sudo apt-get install -y xorg-dev
    sudo apt-get install -y g++
    wget http://www.radiance-online.org/download-install/radiance-source-code/latest-release/latest-release/rad5R0all.tar.gz
    tar xzf rad5R0all.tar.gz
    cd ray
    sudo makeall install

## Ubuntu 14.04, NREL GitHub clone + radiance-online.org support files

    sudo apt-get install -y git
    sudo apt-get install -y csh
    sudo apt-get install -y xorg-dev
    sudo apt-get install -y g++
    mkdir ray
    cd ray
    git clone https://github.com/NREL/Radiance.git --branch combined --single-branch .
    cd ..
    wget http://www.radiance-online.org/download-install/radiance-source-code/archived-releases/latest-release/rad5R0supp.tar.gz
    tar xzf rad5R0supp.tar.gz
    cd ray
    sed --in-place '/more License.txt/d' makeall
    sudo ./makeall install < input.txt 
