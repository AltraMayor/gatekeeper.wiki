This page is a work in progress.

== Obtain VirtualBox ==

== Obtain a VM with Gatekeeper ==

Set up additional interfaces.

== Configure Gatekeeper ==

Setup hugepages:

    $ echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

== Run Gatekeeper ==

    $ sudo ./build/gatekeeper --vdev net_af_packet0,iface=enp0s8 --vdev net_af_packet1,iface=enp0s9