You need these applications installed in order to use LG_Benchmarking

* In all nodes: tshark
 * Installation notes: After installing tshark you must give root access to it. Execute the following commands
 * sudo -s
 * groupadd wireshark
 * usermod -a -G wireshark lg
 * newgrp wireshark
 * chgrp wireshark /usr/bin/dumpcap
 * chmod 750 /usr/bin/dumpcap
 * setcap cap_net_raw,cap_net_admin=eip /usr/bin/dumpcap

* Master Only: 
 * libcairo libpango libwxgtk (gnuplot libraries)
 * gnuplot 4.6. Download it from http://www.gnuplot.info/ (Needed for the Chart-gen)
 * sox (Needed for the finishing sound)