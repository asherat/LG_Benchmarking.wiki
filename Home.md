# LG_Benchmarking
Monitoring and Benchmarking tools for Liquid Galaxy.  
It allows to monitorize Liquid Galaxy while doing a tour, which reads from a txt file in order.  
It shows CPU, Memory, Networking (external, internal [Squid] and synchronization [Viewsyncs]).

# Directory Structure
LG_Benchmarking/  
 3dCharts-Gen/ - Generates a 3D chart from the data obtained  
 Chart-gen/ - contains all required scripts to obtain charts from the benchmark data.  
 Others/ - The files inside this folder are miscellaneous or for future purposes  
 Scripts/ - The main application scripts  
 Tools/ - Additional tools  
 UXL-gen/ - Get UXL(User eXperience Level) from a node or the average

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
Install LG_Benchmarking inside /home/lg/LG_Benchmarking. If it is installed in another folder, please, configure the variables.conf to the new path.  
Then, inside LG_Benchmarking run copyScripts to copy all the necessary scripts to the other nodes of the LG.  
Now you are ready to use the Benchmarking tools.  
If you would like to have the web application, please, get it from php-interface-benchmark https://code.google.com/r/asherat666-g-liquidgalaxy/. The file change.php may need additional configuration regarding the paths.

# Configuration
If LG_Benchmarking is installed in another folder that /home/lg/LG_Benchmarking, please, configure the variables.conf to the new path.  
If ~/personavars is not available in every node's HOME directory or the file is in another path, please, check Chart-gen/config.gnu to adjust the number of nodes 'n'.  
The file Scripts/tours.txt contains a list of tours to be done by Scripts/fullBenchmark. You can change this list to perform other tour-tests that are included in the Scripts/queries.txt file.  
To input tours inside tours.txt do it as follows: "[tourname] [timingJump] -[timingJump]" where 'tourname' is the first name before '@' of an entry in Scripts/queries.txt and timingJump is the time between each point of the tour.  
The file Scripts/queries.txt should be filled with POIs with this pattern "tourname@@<query.txt input>" or "tourname@POI_name@<query.txt input>". You can input new POIs using the Tools/kml2query.sh tool to extract the POIs from a doc.kml inside a kmz file and copying it into queries.txt. To create easy tours read the kml2query file.

## Squid Proxy Cache
In order to disable the cache, add "cache deny all" to /etc/squid3/squid.conf

# Usage
Please read the "INSTALLATION and CONFIGURATION" section first before continuing.  
You have 2 ways of using LG_Benchmarking.
## Terminal
* To have an automatized benchmark, edit tours.txt and run Scripts/fullBenchmark.sh
* If you would like to perform a single tour use /Scripts/Benchmark [tourname] [timingJump] -[timingJump] where tourname should be one of the tags from the queries.txt in Scripts (lleida, bcn, Horsens, etc) and [timingJump] is the time between each jump
* After completing the benchmarking tool, execute Scripts/Analize.sh to get the RAW data processed into readable CSVs in every node. Then, you should execute Scripts/CopyData.sh to gather all this information into the lg1 node Summary dir. 
* Copy the Summary dir to Data/[dirname]
* If you would like to get charts from all the data obtained, execute getAll.sh. The images will be inside Charts including an UXL (User Experience Level) report.
* You also can generate 3D charts by specifying a dir when running getAll.sh. Look at this USAGE script for more info.
* To clean all the RAW and Summary data use cleanBench. No charts will be deleted using this script.

## Web
<s>Please, get the webapp from php-interface-benchmark in https://code.google.com/r/asherat666-g-liquidgalaxy/. The file change.php may need additional configuration regarding the paths. </s>  
Because of the new Release, a new version of the web-application must be done.  
Sorry for the incovenience.

# Acknowledge
I will be very glad if you please send me the image files, averages and hardware specifications from your benchmarking as I'm studying the behaviour of Google Earth in different hardware specs, including rigs with different types of node (heterogenous rigs) and different number of nodes (scalability).  
For any question or bug, please send me an email: asherat666@gmail.com