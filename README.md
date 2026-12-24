[![Sync Twingate UniFi Allowlists](https://github.com/Twingate-Solutions/twingate-unifi-dynamic-lists/actions/workflows/sync-twingate-allowlists.yml/badge.svg?branch=main)](https://github.com/Twingate-Solutions/twingate-unifi-dynamic-lists/actions/workflows/sync-twingate-allowlists.yml)
# Twingate IPs and FQDNs for UniFi Dynamic Lists
This repo is meant to provide a set of constantly up-to-date allowlists for Twingate Infrastructure in .txt format for UniFi Network devices' dynamic lists, so they can be used with Zone-Based firewall rules.

> [!IMPORTANT]
> Allowlisting the Twingate IP block (`167.254.176.0/21`) alone is ***not sufficient***!\
> You must _also_ allowlist the Twingate FQDNs.
> 
> You can allowlist FQDNs alone, or both IPs and FQDNs together, but IPs alone will not work.

## How it maps Twingate Infra to your UniFi Network
> [!TIP]
> **Did you know you can [Deploy a Twingate Connector on a UniFi Cloud Gateway](https://github.com/Twingate-Community/ubiquiti-connector) directly?**\
> This is great if you need remote access to private Resources in your homelab from your mobile device or laptop via Twingate.
> 
> **-OR-**
> 
> If you have IoT or Media Streaming devices that need access to Resources in a Remote Network, but can't install the Twingate Client: You can [deploy a Twingate Headless Client on your UniFi Cloud Gateway](https://github.com/Twingate-Community/ubiquiti-headless-gateway) with DNS-based Resource access for the entire VLAN.

### Region Mapping
The generation script translates all 21 Google Cloud locations (across North/South America, Europe, Middle East, Africa, Asia, and Australia) and 11 DigitalOcean cities from the [Twingate Relay Cluster list](https://www.twingate.com/docs/understanding-relays#relay-cluster-locations) into their corresponding scope identifiers and geofeed metro codes, then collapses adjacent CIDR blocks with Python's `ipaddress.collapse_addresses()` to reduce rule table bloat.

### UniFi Network Integration
On your UniFi Cloud Gateway (UniFi Network 8.1+), create three IP/Domain Groups under Settings > Profiles > IP Groups (or directly inside your Zone-Based / Internet Out firewall rules):
- Import `twingate-fqdn.txt` into a Domain group for TCP 443.
- Import `twingate-ipv4.txt` and `twingate-ipv6.txt` into IPv4 Address/Subnet and IPv6 Address/Subnet groups scoped to outbound `TCP 443`, `TCP 30000–31000`, and `UDP 3478` (or `UDP 1–65535`).

### Raw File URLs
You can set up Dynamic Lists in the UniFi Network console to pull the raw lists directly. For example:
- IPv4: `https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-ipv4.txt`
- IPv6: `https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-ipv6.txt`
- FQDN: `https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-fqdn.txt`

## How to use in the Zone-Based Firewall (ZBF)
To restrict Twingate outbound traffic on a [UniFi Cloud Gateway](https://ui.com/cloud-gateways) with the **Zone-Based Firewall (ZBF)**, you will need to create three Allow policies from your `Internal` (or custom `Connector` / `Client`) zone to the External zone, placed above a default-deny Block All rule. Follow the steps below to set it up using the lists in this Repo.

> [!NOTE]
> More details, such as policy ordering and zone matrices, are covered here: [Zone-Based Firewalls in UniFi](https://help.ui.com/hc/en-us/articles/115003173168-Zone-Based-Firewalls-in-UniFi)

### Step 1: Create UniFi Network Lists (Objects)
First, define your IP address, domain, and port list objects in UniFi Network under `**Settings > Networks > Network Lists**`.\
Create a new list for each of the following, set the "Source" as `Dynamic`, and use the relevant URL below:

**IPv4:**\
`https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-ipv4.txt`

**IPv6:**\
`https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-ipv6.txt`

**Domain:**\
`https://raw.githubusercontent.com/Twingate-Solutions/twingate-unifi-dynamic-lists/main/twingate-fqdn.txt`

**Port:**\
There's not an option to make Port lists dynamic, so just add ports `443` and `30000-31000`

### Step 2: Zone-Based Firewall Rule Layout (`Internal → External`)
In **Settings > Security > Firewall** (or **Settings > Policy Table**), select the **`Internal → External`** zone pair in the Zone Matrix and order your custom policies top-to-bottom as follows:
> [!TIP]
> **Feeling Extra?**\
> Set up a **dedicated custom Zone** (e.g., `Connector` or `Client`) so you can isolate your Twingate Connectors from the rest of your `Internal` LAN devices while restricting their outbound access.

| Order | Policy Name | Source Zone & Target | Destination Zone & Target | Protocol & Port | Action |
| --- | --- | --- | --- | --- | --- |
| **1** | **Allow Twingate Control Plane (FQDN)** | **Internal** (Connector IP or Client VLAN) | **External** → Domain (`Web`): `Twingate-FQDNs` | **TCP** `443` | **Allow** (Auto Allow Return Traffic: **On**) |
| **2** | **Allow Twingate Relays (IPv4 & IPv6)** | **Internal** (Connector IP or Client VLAN) | **External** → IP Groups: `Twingate-IPv4`, `Twingate-IPv6` | **TCP** `Twingate-Relay-TCP` (`443`, `30000-31000`) | **Allow** (Auto Allow Return Traffic: **On**) |
| **3** | **Allow Twingate P2P / STUN (UDP)** | **Internal** (Connector IP or Client VLAN) | **External** → **Any** (or `Twingate-IPv4`/`IPv6` if strict) | **UDP** `1-65535` (minimum `3478`) | **Allow** (Auto Allow Return Traffic: **On**) |
| **4** | **Block Unapproved Egress** *(only if enforcing strict egress)* | **Internal** (Connector IP or VLAN) | **External** → **Any** | **Any** | **Block** |
| *(Built-in)* | *Allow Return Traffic* | *External* | *Internal* | *Any* | *Allow (System Default)* |
| *(Built-in)* | *Allow All Traffic* | *Internal* | *External* | *Any* | *Allow (System Default)* |

### Step 3: UniFi Cloud Gateway Configuration Notes
- **Why Rule 4 Matters.** By default, UniFi's `Internal → External` zone pair ends with a non-deletable system **Allow All** rule. If your goal is strict egress filtering for a dedicated Connector VLAN, you must add a custom **Block All** policy (Rule 4) above the built-in system rules.
- **Domain ("Web") Matching.** UniFi's **Domain** destination criteria inspects SNI/DNS traffic. Make sure your Connectors and Clients use the UniFi Cloud Gateway for DNS (or allow outbound DNS `TCP/UDP 53` to your upstream resolver above Rule 4) so the UDM can map `Twingate-FQDNs` accurately.
- **P2P UDP Destination Scope.** Keep Rule 3's destination set to **Any** (`0.0.0.0/0` & `::/0`) if you want Clients and Connectors to establish direct peer-to-peer tunnels with remote users on arbitrary residential/mobile ISPs. Restricting Rule 3's destination to `Twingate-IPv4`/`IPv6` will still allow STUN (`UDP 3478`) to Twingate's servers, but peer-to-peer traffic will fall back to TCP Relays.
- **No `External → Internal` Rules Needed.** Leave the **`External → Internal`** zone pair at its default **Block All** state -- Twingate never needs inbound connections from the WAN, and enabling **Auto Allow Return Traffic** on Rules 1–3 handles all stateful reply packets.
