

== Reserving an Instance ==

=== Discovering a Node ===

To reserve an instance on Chameleon that can be used for either a Gatekeeper or Grantor server, we will use the resource catalog to select hardware with the necessary properties.

Start from the [https://chameleoncloud.org/hardware hardware page].

* Click on '''Show Advanced Filters'''.
* Enter "net" into the advanced filter keyword field.
* Under Network Adapters > Network Adapters #0 > Vendors, select the checkbox next to '''Intel Corporation'''.
* Under Network Adapters > Network Adapter #1 > Model, select either the checkbox next to '''Ethernet Connection I354 1.0 GbE Backplane''' (for a 1Gb NIC) or '''Ethernet Controller X710 for 10GbE SFP+''' (for a 10Gb NIC).

Click on "View" to see the list of nodes filtered according to our choices.

