## Introduction

These are notes on a Gatekeeper deployment consisting of one Gatekeeper server and two Grantor servers.
They assume Ubuntu 20.04 servers with Gatekeeper installed via [packages](https://github.com/AltraMayor/gatekeeper/releases).

This small deployment is meant to help new users to get started with Gatekeeper, so they can evaluate Gatekeeper, write their policy, and incrementally grow their deployment from this first step.

The network topology is shown below, where the Gatekeeper server has its front port connected to a data center uplink and its back port connected to a router.
The router works as a gateway for a number of servers which provide services to the Internet via the external network, while the internal network is used for administrative purposes.
The Gatekeeper server uses a [patched version](https://github.com/cjdoucette/bird/tree/gatekeeper) of the [Bird](https://bird.network.cz/) routing daemon to establish a full-routing BGP session with the uplink provider and an iBGP session with the router.
The Grantor servers have their front port connected to the external network.
Grantor servers do not have a back port configuration in Gatekeeper, and the internal network link is used solely for administrator access.


```
                                external network
                    +-------------------+-----------+------------+
                    |                   |           | front      | front
              +-----+------+       +----+---+  +----+----+  +----+----+
              |            |       |        |  |         |  |         |
uplink -------+ gatekeeper +-------+ router |  | grantor |  | grantor |
        front |            | back  |        |  |         |  |         |
              +-----+------+       +----+---+  +----+----+  +----+----+
                    |                   |           |            |
                    +-------------------+-----------+------------+
                                internal network

Gatekeeper front IPv4: 10.1.0.1/30
Gatekeeper front IPv6: 2001:db8:1::1/126

Gatekeeper back IPv4: 10.2.0.1/30
Gatekeeper back IPv6: fd00:2::1/126

Router IPv4 on Gatekeeper link: 10.2.0.2/30
Router IPv6 on Gatekeeper link: fd00:2::2/126

External network IPv4 CIDR: 1.2.3.0/20
External network IPv6 CIDR: 2001:db8:123::/48

Grantor front IPv4: 1.2.3.4 and 1.2.3.5
Grantor front IPv6: 2001:db8:123::4 and 2001:db8:123::5
```

### Basic configuration

These steps can be performed for both Gatekeeper and Grantor servers, with the caveat that Grantors only have a front port, so any references to the back port can be ignored.

1. Setup huge pages

The Gatekeeper server in this deployment has 256 GB of RAM.
We reserve 16 GB for the kernel and allocate the remaining 240 GB in 1 GB [huge pages](https://www.kernel.org/doc/Documentation/vm/hugetlbpage.txt).
To pass the appropriate command line parameters to the kernel, edit `/etc/default/grub` and set `GRUB_CMDLINE_LINUX_DEFAULT`, running `update-grub` afterwards.

```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=240"
```

2. Rename front and back ports

It's useful to have friendly interface names in machines with many NICs.
We're going to call the Gatekeeper front and back ports, appropriately, "front" and "back".
This will be done with [systemd link files](https://www.freedesktop.org/software/systemd/man/systemd.link.html).
In the link file, it's important to specify a `Match` section option that doesn't cause the kernel to [rename back the interface](https://github.com/AltraMayor/gatekeeper/wiki/FAQ#How_do_I_address_the_following_log_entry_GATEKEEPER_CPS_mnl_cb_run_cannot_bring_KNI_X_up_No_such_device) once it has been taken control of by Gatekeeper.

For this deployment, we have used the PCI addresses of the interfaces.
It can be obtained via udevadm:

```sh
# udevadm info /sys/class/net/<front port name> | grep ID_PATH=
E: ID_PATH=pci-0000:01:00.0

# udevadm info /sys/class/net/<back port name> | grep ID_PATH=
E: ID_PATH=pci-0000:02:00.0
```

Create systemd link files for the front and back interfaces (the latter only in the Gatekeeper server) and run `update-initramfs -u` afterwards.
An example using the output from the above `udevadm` commands is given below:

```
# /etc/systemd/network/10-front.link
[Match]
Property=ID_PATH=pci-0000:01:00.0
[Link]
Name=front

# /etc/systemd/network/10-back.link
[Match]
Property=ID_PATH=pci-0000:02:00.0
[Link]
Name=back
```

Once these two changes are in place, reboot the machine for them to take effect.
It's also important to remember that DPDK won't take over an interface that is in the UP state, so it's advised to remove the `front` and `back` interfaces from the operating system's network configuration (e.g. `/etc/network/interfaces` in Ubuntu).

### Gatekeeper server configuration

#### Environment variables

The first step is to edit the `/etc/gatekeeper/envvars` and set the `GATEKEEPER_INTERFACES` variable with the PCI addresses of the front and back interfaces:

```sh
GATEKEEPER_INTERFACES="01:00.0 02:00.0"
```

#### Main configuration

For the Gatekeeper server, set `gatekeeper_server` to `true` in `/etc/gatekeeper/main_config.lua`:

```lua
local gatekeeper_server = true
```

Gatekeeper is composed of multiple functional blocks, each one with its own Lua configuration script located in `/etc/gatekeeper`.

##### [GK block](https://github.com/AltraMayor/gatekeeper/wiki/Functional-Block:-GK): `/etc/gatekeeper/gk.lua`

In this file, the following variables have been set as below:

```lua
local flow_ht_size = 250000000
local max_num_ipv4_rules = 1600000
local num_ipv4_tbl8s = 1000
local max_num_ipv6_rules = 200000
local num_ipv6_tbl8s = 50000
```

To calculate these values, we first generated IPv4 and IPv6 routing table dumps from full routing BGP sessions, creating, respectively, the `ipv4-ranges` and `ipv6-ranges` text files, each containing one CIDR per line.
The `max_num_ipv[46]_rules` and `num_ipv[46]_tbl8s` variables are set to a round number that is approximately twice the values given by the [gtctl](https://github.com/andrenth/gtctl) tool as described in the project's [README](https://github.com/andrenth/gtctl/blob/master/README.md) file, using the `gtcl estimate` command, where the `ipv4-ranges` and `ipv6-ranges` files are lists of prefixes obtained from routing table dumps of full routing IPv4 and IPv6 BGP sessions.

```sh
$ gtctl estimate -4 ipv4-ranges
ipv4: rules=849892, tbl8s=451

$ gtctl estimate -6 ipv6-ranges
ipv6: rules=119871, tbl8s=30881
```

The `flow_ht_size` variable is set close to the largest number that enables Gatekeeper to boot up. The larger the flow table, the better Gatekeeper can deal with complex attacks since it can keep state for more flows. To estimate how much memory a given value will consume, multiply `flow_ht_size` by the number of NUMA nodes, two (i.e. the default number of instances of GK blocks per NUMA node), and 256 bytes. The Gatekeeper server in this deployment has two Intel Xeon processors, that is, two NUMA nodes, so our setting consumes 250000000 * 2 * 2 * 256 bytes ~ 238GB. Notice that this value is an upper bound, so it, in fact, consumes less memory than this estimate. Finally, it is worth pointing out that this setup tracks 250000000 * 2 * 2 = 1 billion flows.

#### [Solicitor block](https://github.com/AltraMayor/gatekeeper/wiki/Functional-Block:-SOL): `/etc/gatekeeper/sol.lua`

By default, Gatekeeper limits the request bandwitdh to 5% of the link capacity.
In our deployment, we are using 10 Gbps interfaces for the Gatekeeper server and router, but the external network runs on 1 Gbps ethernet.
With this configuration, 5% of the link capacity would amount to 50% of the external network bandwitdh, so we reduce the request bandwidth rate to 0.5% of the Gatekeeper link capacity:

```lua
local req_bw_rate = 0.005
```

#### [Network block](https://github.com/AltraMayor/gatekeeper/wiki/Network) configuration: `/etc/gatekeeper/net.lua`

In this file, set the variables below according to your network setup.
Examples have been given below for a front port named `front` and a back port named `back`.
In this deployment, the front port belongs to a VLAN and uses LACP, so we set the appropriate VLAN tags for IPv4 and IPv6, and the bonding mode to `staticlib.c.BONDING_MODE_8023AD`.
In our environment, the back port is not in a VLAN, nor does it use link aggregation.
The `back_mtu` variable is set to a high value to account for IP-IP encapsulation in packets sent to the Grantor servers.
Note that the router interface connected to the external network should have a matching MTU for packets sent from the Gatekeeper to the Grantor servers.

```lua
local user = "gatekeeper"

local front_ports = {"front"}
local front_ips = {"10.1.0.1/30", "2001:db8:1::1/126"}
local front_bonding_mode = staticlib.c.BONDING_MODE_8023AD
local front_ipv4_vlan_tag = 1234
local front_ipv6_vlan_tag = 1234
local front_vlan_insert = true
local front_mtu = 1500

local back_ports = {"back"}
local back_ips = {"10.2.0.1/30", "fd00:2::1/126"}
local back_bonding_mode = staticlib.c.BONDING_MODE_ROUND_ROBIN
local back_ipv4_vlan_tag = 0
local back_ipv6_vlan_tag = 0
local back_vlan_insert = false
local back_mtu = 2048
```

#### Other functional blocks

In the remaining Lua configuration files, we simply set the `log_level` variable.
For production use, we specify the `WARNING` level:

```lua
local log_level = staticlib.c.RTE_LOG_WARNING
```

#### Configuring grantors in Gatekeeper

The Grantor servers must be configured using Gatekeeper's [dynamic configuration](https://github.com/AltraMayor/gatekeeper/wiki/Functional-Block:-Dynamic-Config) mechanism.

As illustrated in the network topology description, the two Grantor servers have external IPv4 addresses `1.2.3.4` and `1.2.3.5` and external IPv6 addresses `2001:db8:123::4` and `2001:db8:123::5`.
The router's addresses in the interface connected to the Gatekeeper server's back port are `10.2.0.2` and `fd00:2::2`, and the external network IPv4 and IPv6 CIDR blocks are `1.2.3.0/20` and `2001:db8:123::/48`, respectively.

Create the `/etc/gatekeeper/grantors.lua` file with the following script:

```lua
require "gatekeeper/staticlib"

local dyc = staticlib.c.get_dy_conf()

local addrs = {
  { gt_ip = '1.2.3.4', gw_ip = '10.2.0.2' },
  { gt_ip = '1.2.3.5', gw_ip = '10.2.0.2' },
}
dylib.add_grantor_entry_lb('1.2.3.0/20', addrs, dyc.gk)

local addrs = {
  { gt_ip = '2001:db8:123::4', gw_ip = 'fd00:2::2' },
  { gt_ip = '2001:db8:123::5', gw_ip = 'fd00:2::2' },
}
dylib.add_grantor_entry_lb('2001:db8:123::/48', addrs, dyc.gk)

return "gk: successfully configured grantors for 2 prefixes"
```

In other words, `gt_ip` corresponds to the public IP address associated to the Grantor server's front port, and `gw_ip` is the IP address in the router interface that is connected to the Gatekeeper server.

This script must be sent to Gatekeeper via the `gkctl` tool after Gatekeeper is started.
The best way to do this is to configure a systemd override with an `ExecStartPost` command that runs `gkctl`, with a long enough timeout to account for the Gatekeeper startup delay.
Run `systemctl edit gatekeeper` and insert the following content:

```
[Service]
ExecStartPost=/usr/sbin/gkctl -t 300 /etc/gatekeeper/grantors.lua
TimeoutStartSec=300
```

#### Start Gatekeeper

Simply start and enable Gatekeeper via systemd:

```sh
# systemctl start gatekeeper
# systemctl enable gatekeeper
```

### Grantor server configuration

#### Main configuration

For the Grantor server, set `gatekeeper_server` to `false` in `/etc/gatekeeper/main_config.lua`:

```lua
local gatekeeper_server = false
```

##### [GT block](https://github.com/AltraMayor/gatekeeper/wiki/Functional-Block:-GT): `/etc/gatekeeper/gt.lua`

In this file, the following variables have been set as below:

```lua
local n_lcores = 2
local lua_policy_file = "policy.lua"
local lua_base_directory = "/etc/gatekeeper"
```

#### [Network block](https://github.com/AltraMayor/gatekeeper/wiki/Network) configuration: `/etc/gatekeeper/net.lua`

For Grantor servers, the network configuration is analogous to the one for the Gatekeeper servers, with the exception that there's no back port when running Gatekeeper in Grantor mode.

Here we assume no link aggregation and no VLAN configuration.

```lua
local user = "gatekeeper"

local front_ports = {"front"}
local front_ips = {"1.2.3.4/20", "2001:db8:123::4/48"}
local front_bonding_mode = staticlib.c.BONDING_MODE_ROUND_ROBIN
local front_ipv4_vlan_tag = 0
local front_ipv6_vlan_tag = 0
local front_vlan_insert = false
local front_mtu = 1500
```

#### Other functional blocks

In the remaining Lua configuration files, we simply set the `log_level` variable.
For production use, we specify the `WARNING` level:

```lua
local log_level = staticlib.c.RTE_LOG_WARNING
```

#### The policy script

The Grantor configuration in `gt.lua` points to a Lua policy script.
This script must define a `lookup_policy()` function that is called by the Grantor server to decide whether packets will be forwarded or dropped by the Gatekeeper server.

What a policy script does is highly dependent on the services provided by your network.
The Gatekeeper repository contains an [example policy script](https://github.com/AltraMayor/gatekeeper/blob/master/lua/examples/policy.lua) that can be used as a model for policy writing.

##### Dynamic policies with drib and gtctl

* Fetching IP prefixes

The example policy script loads a file with [Bogon](https://team-cymru.com/community-services/bogon-reference/) prefixes to decline packets whose source addresses belong to these prefixes.
In practice, however, the Bogons list is dynamic and must be kept up to date.

We have used the [Drib](https://github.com/andrenth/drib) tool to manage multiple public online feeds of unwanted IP prefixes such as the Bogons list.
This tool aggregates IP prefixes from configurable online and offline sources and allows each source to be labeled with its own "class", which is just an arbitrary string.
Once the prefixes are aggregated, Drib can render a template, feeding it with the prefixes and their respective class.
We use this class to indicate which action is to be taken for that specific prefix.

To give a concrete example, consider the example policy's [`group` variable](https://github.com/AltraMayor/gatekeeper/blob/master/lua/examples/policy.lua#L28), which is a table of functions that perform different policy decisions:

```lua
local groups = {
  [1] = dcs_friendly,
  [253] = dcs_declined,
  [254] = dcs_malformed,
  [255] = dcs_default,
}
```

In the Drib configuration file we specify that the prefixes obtained from the Bogons source have class `253`, and use the following template to generate a file in a two-column format, where the first column is a network prefix and the second column is its class:

```
{% for entry in ranges -%}
{{entry.range}} {{entry.class}}
{% endfor -%}
```

This file is then read by our policy script, which calls the `lpmlib.lpm_add()` function, passing it the prefix, its length and its class as parameters.
Therefore, Bogon prefixes will have `253` as their label value.
Gatekeeper's in-memory prefix tables can be queried with the `lpmlib.lpm_lookup` function, which will return the label associated to the prefix containing the given source IP address, referred to in the code as the "policy ID".
The label is then used as an index into the `groups` table, allowing us to obtain the appropriate policy decision function:

```lua
local policy_id = lpmlib.lpm_lookup(lpm, ipv4_hdr.src_addr)
if policy_id < 0 then
  return nil
end

return groups[policy_id]
```

A cron job is set up to run the `drib aggregate` command to download the Bogon prefixes and save them in an aggregate file.
We tie everything together by calling the `drib bootstrap --no-download` command in a systemd override `ExecStartPre` command.
This will make Drib read an existing aggregate file (generated by the aforementioned cron job) and render the above template.
When Gateekeeper runs in Grantor mode, it will run the policy script, which will then read the recently-rendered template with the set of prefixes obtained from Drib.

The systemd override can be created with the `systemd edit gatekeeper` command in the Grantor servers.
Add the following content to the override file:

```
[Service]
ExecStartPre=/usr/sbin/drib bootstrap --no-download
```

This ensures the policy script will load up to date data when Gatekeeper starts in Grantor mode.

* Updating policies incrementally

The setup described above works well for the generation of an initial (bootstrap) list of prefixes must be generated on Gatekeeper startup.
However, the Bogons list and similar online unwanted prefix lists are continually updated, and Gatekeeper's in-memory prefix tables should be kept up to date.

To do this, we use the [gtctl](https://github.com/andrenth/gtctl) tool.
This is a tool that is able to parse Drib's aggregate files (generated in the cron job mentioned in the previous section) and compare it to an aggregate file from a previous run, generating sets of new and removed IP addresses.
These sets are used as inputs to render policy update scripts, which `gtctl` then feeds into Gatekeeper via its [dynamic configuration](https://github.com/AltraMayor/gatekeeper/wiki/Functional-Block:-Dynamic-Config) mechanism.

The template simply generates calls to the `add_src_v4()` and `del_src_v4()` functions defined in the policy script (analogously for IPv6):

```lua
function add_src_v4(prefix, id)
  local ip_addr, prefix_len = lpmlib.str_to_prefix(prefix)
  lpmlib.lpm_add(src_lpm_ipv4, ip_addr, prefix_len, id)
end

function del_src_v4(prefix)
  local ip_addr, prefix_len = lpmlib.str_to_prefix(prefix)
  lpmlib.lpm_del(src_lpm_ipv4, ip_addr, prefix_len)
end
```

The `gtctl ` update template is then given by:

```
local function update_lpm_tables()
{%- for entry in ipv4.remove %}
	del_src_v4("{{entry.range}}")
{%- endfor %}

{%- for entry in ipv4.insert %}
	add_src_v4("{{entry.range}}", {{entry.class}})
{%- endfor %}
end

local dyc = staticlib.c.get_dy_conf()
dylib.update_gt_lua_states_incrementally(dyc.gt, update_lpm_tables, false)
```