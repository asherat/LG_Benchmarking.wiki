# LG_Benchmarking
Monitoring and Benchmarking tools for Liquid Galaxy.  
It allows to monitorize Liquid Galaxy while doing a tour, which reads from a txt file in order.  
It shows CPU, Memory, Networking (external, internal [Squid] and synchronization [Viewsyncs]).

# Directory Structure

# Pre-Installation
You need a Liquid Galaxy installation in order to use this tool, if you would like to install it please refer to this page [[Liquid Galaxy Installation|Liquid-Galaxy-Installation]]  

You need these applications installed in order to use LG_Benchmarking

* In all nodes: tshark
  Installation notes: After installing tshark you must give root access to it. Execute the following commands.
 * sudo -s
 * groupadd wireshark
 * usermod -a -G wireshark lg
 * newgrp wireshark
 * chgrp wireshark /usr/bin/dumpcap
 * chmod 750 /usr/bin/dumpcap
 * setcap cap_net_raw,cap_net_admin=eip /usr/bin/dumpcap

* Master Only:
 * sox (Needed for the finishing sound of the benchmark)
 * Install GNUPlot (To create Charts)
   * Install Gnuplot libraries: libcairo2-dev libpango1.0-dev libwxgtk2.8-dev 
    * Get gnuplot 4.6 from http://www.gnuplot.info/ then ./configure; ./make; ./make install

# Installation
Install LG_Benchmarking inside /home/lg/LG_Web-Benchmarking.
Then, inside LG_Web-Benchmarking run copyScripts to copy all the necessary scripts to the other nodes of the LG.  
Now you are ready to use the Benchmarking tools.  
TO BE IMPLEMENTED: If you would like to have the web application, please, get it from php-interface-benchmark https://code.google.com/r/asherat666-g-liquidgalaxy/. The file change.php may need additional configuration regarding the paths.

# Configuration
If LG_Benchmarking is installed in another folder that /home/lg/LG_Web-Benchmarking, please, configure the variables.conf to the new path.  
TO BE IMPLEMENTED: If ~/personavars is not available in every node's HOME directory or the file is in another path, please, check Chart-gen/config.gnu to adjust the number of nodes 'n'.  

## Squid Proxy Cache
In order to disable the cache, add "cache deny all" to /etc/squid3/squid.conf

# Usage
Please read the "INSTALLATION and CONFIGURATION" section first before continuing.  

For any question or bug, please send me an email: asherat666@gmail.com