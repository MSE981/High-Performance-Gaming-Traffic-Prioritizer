# GamingTrafficPrioritizer

A small software router for a Raspberry Pi. It runs in userspace, reads packets with AF_PACKET, and prioritises gaming traffic over bulk downloads. Written in C++23.

The Pi sits between the upstream router and the local network. One Ethernet port faces the internet (WAN), the other faces your devices (LAN).

## What it does

The router puts every IPv4 packet into one of two lanes.

- High lane: gaming and control traffic. Small packets, DNS, ICMP and TCP handshakes use this lane. It is not rate limited.
- Normal lane: bulk traffic. Large packets use this lane. A token bucket caps the total rate.

The global download and upload caps are set in the GUI, in Mb (megabits per second).

## What is in it

- Userspace forwarding over a raw AF_PACKET RX ring and a bounded frame queue. The queue is a fixed ring of 8192 slots allocated once at startup, so the packet path never allocates. It is guarded by a spinlock, not lock-free, and costs about 16.5 MiB per direction, 33 MiB for both.
- Two-tier QoS with a configurable packet-size threshold. A lazily refilled token bucket caps the Normal lane. The bucket depth allows a 100 ms burst, and tokens are refunded when a send fails, so a congested link does not silently report a lower rate than the one configured.
- User-space NAT with SNAT, DNAT, ICMP mapping and session expiry.
- A DHCP server with a GUI-editable address pool and lease time.
- A Qt6 dashboard on the DSI display, rendered through eglfs with no compositor in the way. A 60 Hz timer drives animation and a separate 25 Hz timer refreshes the data, so the plots stay smooth without the UI competing with the data plane. It shows the High/Normal Mb rates, the QoS controls, and a read-only device list.
- CPU frequency locked to the performance governor.

## Hardware and software

- Raspberry Pi with a Cortex-A72 CPU (4 cores) and a second Ethernet adapter.
- C++23, GCC 14, CMake, Qt 6 Widgets, and ethtool.

## Build and run

```bash
chmod +x ./start_release.sh
sudo ./start_release.sh
```

The script checks the dependencies, compiles the release binary and starts the GUI on the DSI display. The binary is `build/GamingTrafficPrioritizer`. Run it from the repo root so it finds `config/config.txt`.

The data plane needs raw sockets and the ability to change interface flags, so run as root. NetworkManager owns the WAN address.

## Configuration

`config/config.txt` holds the defaults. Every key is optional. The GUI rewrites this file when you close the app.

```ini
IFACE_WAN=eth0
IFACE_LAN=eth1
ROUTER_IP=192.168.12.1
APPLY_ROUTER_IP_TO_LAN=true
LAN_PREFIX_LEN=24

ENABLE_ACCELERATION=true
LARGE_PACKET_THRESHOLD=1000

enable_nat=true
enable_dhcp=true
DHCP_POOL_START=192.168.12.10
DHCP_POOL_END=192.168.12.255
```

A few notes:

- `ROUTER_IP` is the gateway handed to DHCP clients. It must be in the same subnet as the DHCP pool.
- `APPLY_ROUTER_IP_TO_LAN` sets the kernel address on the LAN interface at startup. Turn it off if you use netplan or systemd-networkd.
- `LARGE_PACKET_THRESHOLD` is the packet size in bytes. Smaller packets go to the High lane.
- `ENABLE_ACCELERATION=true` turns on QoS. Set it to false for a plain bridge.
- NAT uses the WAN address that NetworkManager assigns. There is no static WAN IP setting.

## Architecture

The four CPU cores take separate jobs.

- Cores 2 and 3 run the two forwarding directions (WAN to LAN, LAN to WAN). Each direction has a receive thread and a processing thread pinned to that core.
- Cores 0 and 1 run the GUI, the watchdog service threads, the DHCP controller and the shutdown helper.

The packet path is event driven. Threads wait with blocking `poll()` on sockets and eventfds. The Shaper reports each send result through a `std::function` callback, and packet events go to a small callback registry.

The code splits into a few layers:

- `App` is the composition root. It owns the engines, shapers, control plane, forwarding engine and network config, and it sequences start and stop.
- `Forward_Engine` runs the two data-plane workers with their RX and processing threads.
- `ControlPlane` runs the periodic service threads and the control-event thread, and drives the `ParameterServices` tick objects.
- `NetworkConfig` aligns the LAN interface with the DHCP pool subnet.
- `Lifecycle` owns shutdown signalling.
- The `_util` modules hold the low-level helpers: `TxFrameOutput_util`, `ForwardingState_util`, `Network_util`, `Types_util`, `Headers_util`, `Units_util`, `Scheduler_util`, `SystemOptimizer_util` and `EventCallbacks_util`.

## What this is not

- Not a firewall or a DNS cache. Those services were removed.
- Not a multi-WAN router and it does not bridge several LAN ports. One WAN, one LAN.
- Not headless. The GUI is the only start path.
- It is a userspace router. The kernel forwards only where the start script sets the rules.

## Known limitations

- There is no unit-test framework. Correctness rests on the startup self-test, which builds raw Ethernet frames in-process and checks the NAT, ICMP and DHCP paths. That test needs root and real interfaces, so it cannot run in CI.
- The numbers in the GUI are live counters, not a benchmark. No formal comparison of throughput, packet rate or latency with QoS on and off has been published.
- The shaper spinlock busy-waits without a `pause` hint. Contention across cores would burn CPU; under heavier load a single-producer single-consumer ring would be the better design.
- The compile flags are tuned for `cortex-a72`. Any other target needs different flags.

## Social media 
http://xhslink.com/o/4Y6GghFouzZ
https://xhslink.cn/o/2kWYZVcDf2W

## License

MIT. See [`LICENSE`](LICENSE).
