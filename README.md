### C1-Level Reformulation of Your Input
> *"Please provide step-by-step instructions for configuring the VMware virtual network topology and assigning the static IPv4 addresses `10.50.0.10/24`, `10.50.0.20/24`, `10.50.0.30/24`, and `10.50.0.40/24` across VM-1, VM-2, VM-3, and VM-4."*

---

### Part 1 — VMware Virtual Network Setup (Recommended Dual-NIC Layout)

For the cleanest deployment—allowing `apt-get` / `pip` package installation **and** a completely isolated `10.50.0.0/24` cyber-physical attack network—attach **two virtual adapters** to each of the four VMs in VMware (`VM Settings -> Add -> Network Adapter`):

1. **Network Adapter 1 (`NAT`):** Provides outbound internet access for `apt-get update`, `pip install`, and easy `scp` transfers from your host. *(Optional: you may disconnect Adapter 1 once provisioning completes to demonstrate true air-gapped operation.)*
2. **Network Adapter 2 (`LAN Segment` named `Sentinel-SOC-LAN` — or `Host-Only`):** Set all four VMs to the exact same custom **LAN Segment** (in VMware Workstation: `Settings -> Network Adapter 2 -> LAN segment -> LAN Segments... -> Add -> Sentinel-SOC-LAN`).
   * *Tip:* If editing the `.vmx` file directly while a VM is powered off, set `ethernet1.virtualDev = "vmxnet3"` so Ubuntu uses the high-performance `vmxnet3` driver (which supports native eBPF/XDP).

> *(If you prefer a **single** NIC per VM without NAT, connect only Adapter 1 to `Sentinel-SOC-LAN` after running `apt-get`, and apply the commands below to that single interface instead of the second interface.)*

---

### Part 2 — Identify the Exact Interface Name Inside Each VM

After booting each VM, run the following command to identify which interface corresponds to the `Sentinel-SOC-LAN` adapter (typically `ens34` or `ens192` if Adapter 1 is `ens33`, or `ens33`/`ens160` if single-NIC):

```bash
ip -br link
```
Look for the non-`lo` interface that does **not** yet have an IPv4 address from NAT (for example, `ens34` on Ubuntu or `eth1` on Kali). Substitute that exact interface name (`<LAN_IF>`) in the steps below.

---

### Part 3 — Configure Static IPs on `VM-1`, `VM-2`, and `VM-3` (Ubuntu 26.04 via Netplan)

Note that because `10.50.0.0/24` is an isolated internal LAN segment, **do not** set a default gateway (`routes`) on `<LAN_IF>`—leave internet routing on the NAT adapter (`ens33`) so there is no routing conflict.

#### On `VM-1` (Sentinel Manager — `10.50.0.10/24`)
```bash
LAN_IF="ens34"   # Replace with your actual LAN interface from `ip -br link`
sudo tee /etc/netplan/99-sentinel-lan.yaml << EOF
network:
  version: 2
  ethernets:
    ${LAN_IF}:
      dhcp4: no
      addresses:
        - 10.50.0.10/24
EOF
sudo chmod 600 /etc/netplan/99-sentinel-lan.yaml
sudo netplan apply
ip -br -4 addr show dev "${LAN_IF}"
```

#### On `VM-2` (Sentinel Client #1 IT/Canary — `10.50.0.20/24`)
```bash
LAN_IF="ens34"   # Replace with your actual LAN interface from `ip -br link`
sudo tee /etc/netplan/99-sentinel-lan.yaml << EOF
network:
  version: 2
  ethernets:
    ${LAN_IF}:
      dhcp4: no
      addresses:
        - 10.50.0.20/24
EOF
sudo chmod 600 /etc/netplan/99-sentinel-lan.yaml
sudo netplan apply
ip -br -4 addr show dev "${LAN_IF}"
```

#### On `VM-3` (Sentinel Client #2 OT/CPS — `10.50.0.30/24`)
```bash
LAN_IF="ens34"   # Replace with your actual LAN interface from `ip -br link`
sudo tee /etc/netplan/99-sentinel-lan.yaml << EOF
network:
  version: 2
  ethernets:
    ${LAN_IF}:
      dhcp4: no
      addresses:
        - 10.50.0.30/24
EOF
sudo chmod 600 /etc/netplan/99-sentinel-lan.yaml
sudo netplan apply
ip -br -4 addr show dev "${LAN_IF}"
```

*(Note: If `VM-2` or `VM-3` is Ubuntu Desktop using `NetworkManager`, Netplan still applies cleanly—or you can verify `renderer: NetworkManager` inside `99-sentinel-lan.yaml` if NetworkManager manages your interfaces.)*

---

### Part 4 — Configure Static IP on `VM-4` (Kali Linux — `10.50.0.40/24`)

Kali Linux manages interfaces via `NetworkManager` (`nmcli`). Replace `eth1` below with your Kali LAN interface from `ip -br link`:

```bash
LAN_IF="eth1"    # Replace with your actual Kali LAN interface (e.g., eth1 or eth0)
sudo nmcli con delete "sentinel-lan" 2>/dev/null || true
sudo nmcli con add type ethernet ifname "${LAN_IF}" con-name "sentinel-lan" \
  ipv4.method manual ipv4.addresses 10.50.0.40/24 ipv4.never-default yes
sudo nmcli con up "sentinel-lan"
ip -br -4 addr show dev "${LAN_IF}"
```

*(Alternatively in Kali Desktop GUI: click the top-right network icon $\rightarrow$ **Edit Connections** $\rightarrow$ select the second Ethernet connection $\rightarrow$ **IPv4 Settings** $\rightarrow$ Method: **Manual** $\rightarrow$ Address `10.50.0.40`, Netmask `255.255.255.0`, Gateway blank $\rightarrow$ check **"Use this connection only for resources on its network"** $\rightarrow$ Save.)*

---

### Part 5 — Verify Inter-VM Reachability Across All 4 VMs

From **`VM-4` (`Kali`, `10.50.0.40`)**, verify direct Layer-3 connectivity across the entire isolated VMware LAN before installing the `.deb` packages:

```bash
ping -c 2 10.50.0.10   # VM-1 Manager
ping -c 2 10.50.0.20   # VM-2 Client #1 (IT/Canary)
ping -c 2 10.50.0.30   # VM-3 Client #2 (OT/CPS)
```

*(If `ufw` firewall is enabled on any Ubuntu VM, allow the `10.50.0.0/24` SOC subnet cleanly via `sudo ufw allow from 10.50.0.0/24`.)*

Once all four VMs respond to `ping`, proceed with copying the `.deb` packages and running `provision_vm1_manager.sh`, `provision_vm2_client_it.sh`, `provision_vm3_client_ot.sh`, and `provision_vm4_kali_redteam.sh`—and remember to run the Step 1 packaging script from our previous turn first if you have not yet rebuilt the self-contained OpenVINO `.deb` packages.
