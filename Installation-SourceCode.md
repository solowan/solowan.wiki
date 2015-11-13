# **Installation (Source Code)**

To install OpenNOP-SoloWAN:

1. Download code from git repository:

    `git clone https://github.com/centeropenmiddleware/solowan.git`

1. Install required packages:

 *  For Debian / Ubuntu:

    `apt-get install iptables build-essential autoconf autogen psmisc libnetfilter-queue-dev libreadline-dev`

 * For RedHat / Fedora:

    `yum install iptables psmisc libnetfilter_queue-devel readline-devel`

1. Compile and install:

    `cd solowan/opennop/opennop-daemon`

    `./autogen.sh`

    `./configure`

    `make`

    `make install`

1. Copy default configuration:

    `mkdir /etc/opennop`

    `cp opennopd/opennop.conf /etc/opennop`
