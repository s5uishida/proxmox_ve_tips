# Proxmox VE TIPS
Here are some tips for creating VMs on a Proxmox VE.
For more information on performance tweaks, please refer [here](https://pve.proxmox.com/wiki/Performance_Tweaks).

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Networking](#networking)
  - [How to enable promiscuous mode of a network interface on a VM](#enable_promisc)
  - [Linux Bridge and VM MTU Configuration for 5G CN on Proxmox VE 9.2](#mtu_pve_92)
- [Troubleshooting](#trouble)
  - [When starting MongoDB, an illegal instruction occurs and MongoDB crashes](#mongodb_crash)
  - [While building srsRAN_Project, an error occurs due to missing F16C, FMA and BMI instructions](#srsran_build_crash)
  - [An error occurs on VM in related to Secure Boot](#error_related_to_secure_boot)
- [Performance Improvement](#perf_imp)
  - [Filesystem mount option](#mount_opt)
  - [Selecting the format type of disk when creating a VM](#select_disk_format_type)
  - [Selecting the cache type of disk](#select_disk_cache_type)
  - [VirtIO paravirtualized NIC](#virtio_nic)

---

<a id="networking"></a>

## Networking

<a id="enable_promisc"></a>

### How to enable promiscuous mode of a network interface on a VM

To verify packets on a network, it is useful to enable promiscuous mode of the network interface connected to that network on another VM and capture packets.

First, for the bridge interface of a Proxmox VE machine linked to the network interface of the VM for which you want to enable promiscuous mode, set the retention time of learned MAC addresses to zero so that it acts as a repeater HUB.
Then, enable promiscuous mode of the network interface linked to the bridge interface.

The following example sets `setageing` of the bridge interface `vmbr3` of a Proxmox VE machine to zero and enables promiscuous mode of the network interface `ens20` linked to `vmbr3`.

**On Proxmox VE machine**  
```
# brctl setageing vmbr3 0
```
If you want to disable the forwarding delay, please make the following additional setting.
```
# brctl setfd vmbr3 0
```
**On VM**  
```
# ip link set ens20 promisc on
```
Then, you will be able to use `tcpdump` or `tshark` to capture packets which destinations are not just the MAC addresses of the network interfaces on the VM.
Also, with `tshark` you may use multiple network interfaces as the following example.
```
# tshark -i ens20 -i ens21 -w output.pcap
```

<a id="mtu_pve_92"></a>

### Linux Bridge and VM MTU Configuration for 5G CN on Proxmox VE 9.2

In my environment, the MTU for the Proxmox VE 9.2 host's Linux Bridges is configured as follows.

| Interface | Linux Bridge | MTU |
| --- | --- | --- |
| N3 | vmbr3 | 9000 |
| N4 | vmbr4 | 9000 |
| N6 | vmbr6 | 9000 |

I have configured the MTU for each VM's interface as follows.

| Interface | MTU |
| --- | --- |
| N3 | 1500 |
| N4 | 1500 |
| N6 | 1500 |

However, for the interface of the UPG-VPP (DPDK/VPP) VM, its MTU is set as follows.

| Interface | MTU |
| --- | --- |
| N3 | `Same as bridge` |
| N4 | `Same as bridge` |
| N6 | `Same as bridge` |

Since the Linux Bridge MTU is set to 9000 above, the interface MTU automatically becomes 9000 in this case.

<a id="trouble"></a>

## Troubleshooting

<a id="mongodb_crash"></a>

### When starting MongoDB, an illegal instruction occurs and MongoDB crashes

If an illegal instruction occurs and MongoDB crashes when starting MongoDB, refer to [this](https://github.com/RocketChat/Rocket.Chat/issues/33495) and select `host` as the Type in the `Edit: Processors` dialog to enable AVX instruction for CPU of VM.

<img src="./images/pve_edit_processor.png" title="./images/pve_edit_processor.png" width=600px></img>

<a id="srsran_build_crash"></a>

### While building srsRAN_Project, an error occurs due to missing F16C, FMA and BMI instructions

If an error occur while building srsRAN Project due to missing F16C, FMA and BMI instructions, select `host` as the Type in the `Edit: Processors` dialog to enable these instructions for CPU of VM.

<img src="./images/pve_edit_processor.png" title="./images/pve_edit_processor.png" width=600px></img>

<a id="error_related_to_secure_boot"></a>

### An error occurs on VM in related to Secure Boot

If an error occurs on VM in related to Secure Boot, try selecting `SeaBIOS` in the `Edit: BIOS` dialog.

<img src="./images/pve_edit_bios.png" title="./images/pve_edit_bios.png" width=250px></img>

<a id="perf_imp"></a>

## Performance Improvement

<a id="mount_opt"></a>

### Filesystem mount option

I have added `noatime` to the mount option of SSD storages in a Proxmox VE machine.
And not using swap. Also, I have configured as the same for VMs.

<a id="select_disk_format_type"></a>

### Selecting the format type of disk when creating a VM

When creating a VM, the format type of disk `Raw disk image (raw)` is a little faster than `QEMU image format (qcow2)`.

<img src="./images/pve_disk.png" title="./images/pve_disk.png" width=600px></img>

<a id="select_disk_cache_type"></a>

### Selecting the cache type of disk

According to [this](https://qiita.com/disksystem/items/b18412a69fdbf2fac0fc) (in Japanese), with regard to the cache type of disk, `Write back` for HDD is a little faster than `Write back (unsafe)`.
`Write back (unsafe)` for SSD is a little faster than `Write back`.
It is also recommended to turn on the `IO thread`.

**For HDD**

<img src="./images/pve_hdd_cache.png" title="./images/pve_hdd_cache.png" width=500px></img>

**For SSD**

Also turn on `SSD emulation`.

<img src="./images/pve_ssd_cache.png" title="./images/pve_ssd_cache.png" width=500px></img>

<a id="virtio_nic"></a>

### VirtIO paravirtualized NIC

For maximum performance, a VirtIO paravirtualized NIC is recommended.
You may use the network with DPDK and XDP on a Linux OS that supports VirtIO.
For example, you may use N3 and N6 interfaces with [UPG-VPP](https://github.com/travelping/upg-vpp) (with DPDK) or [eUPF](https://github.com/edgecomllc/eupf) (eBPF/XDP native driver mode) on VirtIO.

A quick measurement using iperf3  on a VirtIO network between two Ubuntu 24.04 VMs on a Proxmox VE machine with an Intel Core-i5 10400 CPU showed the following results:

| A--B | 1) TCP<br>throughput | 2) UDP<br>throughput | 2) UDP<br>packet loss | 3) RTT<br>(msec) |
| --- | --- | --- | --- | --- |
| 192.168.16.151 -- 192.168.16.152 | S:32.3 Gbps<br>R:32.2 Gbps | S:5.00 Gbps<br>R:4.16 Gbps | 17 % | 0.266 |

<details><summary>1. iperf3 -c 192.168.16.152</summary>

```
# iperf3 -c 192.168.16.152
Connecting to host 192.168.16.152, port 5201
[  5] local 192.168.16.151 port 39770 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  3.85 GBytes  33.0 Gbits/sec    0   1.52 MBytes       
[  5]   1.00-2.00   sec  4.20 GBytes  36.1 Gbits/sec    0   1.72 MBytes       
[  5]   2.00-3.00   sec  4.00 GBytes  34.3 Gbits/sec    0   1.91 MBytes       
[  5]   3.00-4.00   sec  3.97 GBytes  34.1 Gbits/sec    0   1.91 MBytes       
[  5]   4.00-5.00   sec  3.90 GBytes  33.5 Gbits/sec    0   1.91 MBytes       
[  5]   5.00-6.00   sec  3.80 GBytes  32.6 Gbits/sec    0   1.91 MBytes       
[  5]   6.00-7.00   sec  3.75 GBytes  32.3 Gbits/sec    0   2.01 MBytes       
[  5]   7.00-8.00   sec  3.37 GBytes  29.0 Gbits/sec    0   2.01 MBytes       
[  5]   8.00-9.00   sec  3.12 GBytes  26.8 Gbits/sec    0   2.01 MBytes       
[  5]   9.00-10.00  sec  3.58 GBytes  30.8 Gbits/sec    0   2.01 MBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  37.6 GBytes  32.3 Gbits/sec    0             sender
[  5]   0.00-10.00  sec  37.5 GBytes  32.2 Gbits/sec                  receiver

iperf Done.
```

</details>

<details><summary>2. iperf3 -c 192.168.16.152 -u -b 5G</summary>

```
# iperf3 -c 192.168.16.152 -u -b 5G
Connecting to host 192.168.16.152, port 5201
[  5] local 192.168.16.151 port 56370 connected to 192.168.16.152 port 5201
[ ID] Interval           Transfer     Bitrate         Total Datagrams
[  5]   0.00-1.00   sec   596 MBytes  5.00 Gbits/sec  431303  
[  5]   1.00-2.00   sec   596 MBytes  5.00 Gbits/sec  431586  
[  5]   2.00-3.00   sec   596 MBytes  5.00 Gbits/sec  431697  
[  5]   3.00-4.00   sec   596 MBytes  5.00 Gbits/sec  431618  
[  5]   4.00-5.00   sec   586 MBytes  4.92 Gbits/sec  424548  
[  5]   5.00-6.00   sec   606 MBytes  5.08 Gbits/sec  438949  
[  5]   6.00-7.00   sec   596 MBytes  5.00 Gbits/sec  431332  
[  5]   7.00-8.00   sec   597 MBytes  5.00 Gbits/sec  431982  
[  5]   8.00-9.00   sec   596 MBytes  5.00 Gbits/sec  431667  
[  5]   9.00-10.00  sec   596 MBytes  5.00 Gbits/sec  431625  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-10.00  sec  5.82 GBytes  5.00 Gbits/sec  0.000 ms  0/4316307 (0%)  sender
[  5]   0.00-10.00  sec  4.85 GBytes  4.16 Gbits/sec  0.001 ms  723129/4316307 (17%)  receiver

iperf Done.
```

</details>

<details><summary>3. ping 192.168.16.152 -c 10</summary>

```
# ping 192.168.16.152 -c 10
PING 192.168.16.152 (192.168.16.152) 56(84) bytes of data.
64 bytes from 192.168.16.152: icmp_seq=1 ttl=64 time=0.229 ms
64 bytes from 192.168.16.152: icmp_seq=2 ttl=64 time=0.272 ms
64 bytes from 192.168.16.152: icmp_seq=3 ttl=64 time=0.243 ms
64 bytes from 192.168.16.152: icmp_seq=4 ttl=64 time=0.269 ms
64 bytes from 192.168.16.152: icmp_seq=5 ttl=64 time=0.281 ms
64 bytes from 192.168.16.152: icmp_seq=6 ttl=64 time=0.256 ms
64 bytes from 192.168.16.152: icmp_seq=7 ttl=64 time=0.282 ms
64 bytes from 192.168.16.152: icmp_seq=8 ttl=64 time=0.250 ms
64 bytes from 192.168.16.152: icmp_seq=9 ttl=64 time=0.281 ms
64 bytes from 192.168.16.152: icmp_seq=10 ttl=64 time=0.298 ms

--- 192.168.16.152 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9242ms
rtt min/avg/max/mdev = 0.229/0.266/0.298/0.020 ms
```

</details>

