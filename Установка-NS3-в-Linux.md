## Содержание  
[Debian 8](#debian8)  
[Debian 7](#debian7)  
[RHEL 7](#rhel7)  
[Fedora 19](fedora19)  
[Ubuntu 14.04](#ubuntu14.04)  
[Ubuntu 12.04](#ubuntu14.04)  

<a name="debian8"/>
### Debian 8
1
<a name="debian7"/>
### Debian 7
1

<a name="rhel7"/>
### RHEL7
1

<a name="fedora19"/>
### Fedora 19
```
wget https://www.nsnam.org/release/ns-allinone-3.18.tar.bz2
mkdir soft
tar -jxvf ns-allinone-3.18.tar.bz2 -C soft
cd soft/ns-allinone-3.18/
yum install gcc gcc-c++
./build.py

>GNU Scientific Library (GSL)  : not enabled (GSL not found)
yum install gsl gsl-devel

>SQlite stats data output      : not enabled (library 'sqlite3' not found)
yum install sqlite-devel

>Python Bindings               : not enabled (Python library or headers missing)
 yum install python-devel

>Python API Scanning Support   : not enabled (Missing 'pygccxml' Python module)
yum install gccxml
wget ftp://ftp.pbone.net/mirror/ftp5.gwdg.de/pub/opensuse/repositories/devel:/languages:/python/bleeding_edge_python_Factory/noarch/python-pygccxml-1.0.0-2.18.noarch.rpm
rpm -i python-pygccxml-1.0.0-2.18.noarch.rpm
```
<a name="ubuntu14.04"/>
### Ubuntu 14.04
Быстрая установка
>sudo apt-get install python-dev python-pygccxml libgtk2.0-dev libxml2-dev sqlite3 libsqlite3-dev libgoocanvas-dev libgoocanvas-2.0-dev python-pygraphviz libgoocanvasmm-1.0-5 libgoocanvasmm-2.0-6 libgoocanvas3 libgoocanvas-dev python-pygoocanvas libgsl0-dev libopenmpi-dev gdb valgrind doxygen


<a name="ubuntu 12.04"/>
### Ubuntu 12.04
Быстрая установка
>sudo apt-get install python-dev python-pygccxml libgtk2.0-dev libxml2-dev sqlite3 libsqlite3-dev libgoocanvas-dev libgoocanvas-2.0-dev python-pygraphviz libgoocanvasmm-1.0-5 libgoocanvasmm-2.0-6 libgoocanvas3 libgoocanvas-dev python-pygoocanvas libgsl0-dev libopenmpi-dev gdb valgrind doxygen flex bison libboost-all-dev python-kiwi python-gnomedesktop

Медленная установка
```
wget https://www.nsnam.org/release/ns-allinone-3.18.tar.bz2
mkdir soft
tar -jxvf ns-allinone-3.18.tar.bz2 -C soft
cd soft/ns-allinone-3.18/
sudo apt-get install gcc g++
./build.py
>Python Bindings               : not enabled (Python library or headers missing)
sudo apt-get install python-dev
>Python API Scanning Support   : not enabled (Missing 'pygccxml' Python module)
sudo apt-get install python-pygccxml
>GtkConfigStore                : not enabled (library 'gtk+-2.0 >= 2.12' not found)
sudo apt-get install libgtk2.0-dev
> XmlIo                         : not enabled (library 'libxml-2.0 >= 2.7' not found)
sudo apt-get install libxml2-dev
>NS-3 OpenFlow Integration     : not enabled (Required boost libraries not found)
????
>SQlite stats data output      : not enabled (library 'sqlite3' not found)
 sudo apt-get install sqlite3 libsqlite3-dev
 
>PyViz visualizer              : not enabled (Missing python modules: goocanvas, pygraphviz)
sudo apt-get install libgoocanvas-dev libgoocanvas-2.0-dev python-pygraphviz libgoocanvasmm-1.0-5 libgoocanvasmm-2.0-6 libgoocanvas3 libgoocanvas-dev python-pygoocanvas
 
>GNU Scientific Library (GSL)  : not enabled (GSL not found)
 sudo apt-get install libgsl0-dev
 
--------------------------------------------------------
>MPI Support                   : not enabled (mpic++ not found)
sudo apt-get install libopenmpi-dev
 
>Установка отладчика
sudo apt-get install gdb valgrind
 
>Документация
sudo apt-get install doxygen
 
>Network Simulation Cradle     : not enabled (NSC not found (see option --with-nsc))
Network Simulation Cradle (nsc) требует установки лексического анализатора flex и парсераbison
sudo apt-get install flex bison
во время запуска может появляться сообщение "Could not load plugin 'show_last_packets.py': No module named kiwi.ui.objectlist"
sudo apt-get install python-kiwi
во время запуска может появляться сообщение "Could not load icon applets-screenshooter due to missing gnomedesktop Python module"
sudo apt-get install python-gnomedesktop

http://www.nsnam.org/wiki/index.php/Network_Simulation_Cradle_Integration
http://researchcommons.waikato.ac.nz/bitstream/handle/10289/3287/thesis.pdf?sequence=1
http://research.wand.net.nz/software/nsc.php

>NS-3 OpenFlow Integration     : not enabled (Required boost libraries not found)
Библиотеки boost для поддержки openflowswitch
 sudo apt-get install libboost-all-dev
------------------------------------------------------------
apt-get install openvswitch-controller mininet ?????
```