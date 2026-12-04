# EdgeRouter 6P: Setting Up a Separate Test Network on eth3

## Beginner-friendly implementation guide

**Audience:** Someone new to networking\
**Purpose:** Reproduce the working internet connection on the EdgeRouter
6P's `eth3` port without interrupting the existing production network.

## 1. What this guide accomplishes

This guide documents how to create a separate test network on an
EdgeRouter 6P. A laptop connected directly to `eth3` receives an IP
address automatically and can access the internet.

The working test network uses:

-   EdgeRouter interface: `eth3`
-   Router address: `192.168.3.1/24`
-   Laptop address observed during testing: `192.168.3.50`
-   Default gateway: `192.168.3.1`
-   DNS server given to clients: `192.168.3.1`
-   Outbound internet interface: `eth0`
-   Source NAT (masquerade) source network: `192.168.3.0/24`

**Important:** This creates a separate local network, not a second ISP
connection. Both `eth1` and `eth3` use the existing WAN connection
through `eth0`.

The Stormshield SN310 is not configured in this guide. The goal is to
establish and verify the EdgeRouter `eth3` connection before adding the
firewall.

## 2. Understand the network

The EdgeRouter connects local networks to the internet. In this setup,
`eth0` is the WAN port (toward the internet), while `eth1` and `eth3`
are LAN-side connections.

  -----------------------------------------------------------------------
  Interface               Purpose                 Address / configuration
  ----------------------- ----------------------- -----------------------
  `eth0`                  WAN / ISP connection    Existing configuration;
                                                  do not change

  `eth1`                  Existing production LAN Router address reported
                                                  as `192.168.2.1/24`

  `eth3`                  New test LAN            `192.168.3.1/24`

  Management access       EdgeRouter              `10.0.0.254` (as
                          administration          reported during setup)
  -----------------------------------------------------------------------

Intended layout:

``` text
                  Internet / ISP
                        |
                      eth0
                 EdgeRouter 6P
                   /         \
                eth1         eth3
                 |             |
           Existing LAN    Test network
           UniFi switch    192.168.3.0/24
           and devices          |
                           Test laptop
```

The two local networks are:

-   Production LAN: `192.168.2.0/24`
-   Test LAN: `192.168.3.0/24`

The `/24` notation means subnet mask `255.255.255.0`. Devices on the
test network use addresses in the `192.168.3.x` range.

### Protect the production network

Do not change these while setting up `eth3`:

-   `eth0` WAN settings
-   `eth1` production LAN settings
-   Existing production DHCP configuration
-   Existing production NAT rules
-   Existing UniFi switch uplink or production Wi-Fi
-   Existing EdgeRouter management access

Do not use a Basic Setup or WAN+2LAN wizard for this task. Such wizards
can replace existing configuration and may interrupt service.

## 3. Back up the EdgeRouter configuration

Before changing router settings:

1.  Sign in to the EdgeRouter web interface.
2.  Open **System**.
3.  Find the configuration backup or download configuration option.
    Wording varies by EdgeOS release.
4.  Download the current configuration file.
5.  Store it somewhere safe.

Also record or take screenshots of the current interface, DHCP, NAT and
firewall settings.

## 4. Configure and verify eth3

In EdgeOS, open **Dashboard → Interfaces**.

Find `eth3` and confirm:

  Setting     Required value
  ----------- --------------------------------
  Interface   `eth3`
  Address     `192.168.3.1/24`
  Role        Independent test LAN interface

The port should be independent, not accidentally part of `switch0` or a
bridge that combines it with the production LAN.

Do not change the existing `eth1` or `eth0` settings.

## 5. Configure DHCP for eth3

**DHCP** automatically gives a connected device the network settings it
needs.

In EdgeOS, open **Services → DHCP Server**. First check whether a DHCP
server already exists for `192.168.3.0/24`. Do not create a duplicate
server for the same subnet.

If one does not exist, create a DHCP server for the `eth3` network with
these example settings:

  DHCP setting                  Value
  ----------------------------- ----------------------------
  Name                          `LAN3-DHCP`
  Subnet                        `192.168.3.0/24`
  Router / default gateway      `192.168.3.1`
  Address pool start            `192.168.3.100`
  Address pool end              `192.168.3.200`
  DNS server given to clients   `192.168.3.1`
  Lease time                    `86400` seconds (24 hours)

The address pool is an example. Ensure it does not overlap with manually
assigned addresses on the same subnet.

The router address `192.168.3.1` is the gateway clients use to reach
networks outside their own subnet. The DNS setting tells clients to ask
the EdgeRouter at `192.168.3.1` to resolve names such as `google.com`.

After applying DHCP, a laptop connected to `eth3` should receive a
`192.168.3.x` address.

## 6. Configure outbound NAT for eth3

**NAT** allows a device using a private address such as `192.168.3.50`
to communicate with the internet by translating its source address as
traffic leaves the WAN interface.

In EdgeOS, open **Firewall/NAT → NAT** and inspect existing source NAT
rules.

The additional rule used for the test network was:

  NAT setting           Value
  --------------------- ------------------
  Description           `NAT-LAN3`
  Enabled               Yes
  Outbound interface    `eth0`
  Translation           Use Masquerade
  Protocol              All protocols
  Source address        `192.168.3.0/24`
  Source port           Blank
  Destination address   Blank
  Destination port      Blank

This rule means traffic originating from `192.168.3.0/24` and leaving
through `eth0` is source-translated using masquerading.

**Do not replace or modify the existing production NAT rule.** The test
network uses its own rule.

After creating the rule, make sure it is applied/committed and saved
using the EdgeOS controls.

## 7. Enable DNS forwarding for eth3

**DNS** translates names such as `google.com` into IP addresses. In this
setup, DHCP gives the laptop DNS server address `192.168.3.1`. The
EdgeRouter must therefore accept DNS requests on `eth3` and forward them
to upstream DNS servers.

In EdgeOS, open **Services → DNS** and find **DNS Forwarding**.

1.  Check which interfaces are listed as DNS forwarding/listening
    interfaces.
2.  Add `eth3` if it is missing.
3.  Keep existing entries such as `eth1`. Add `eth3`; do not replace
    production entries.
4.  Check that upstream DNS servers are configured.

Public DNS servers used for direct tests:

  Provider     Primary     Secondary
  ------------ ----------- -----------
  Cloudflare   `1.1.1.1`   `1.0.0.1`
  Google       `8.8.8.8`   `8.8.4.4`

Cloudflare was the suggested upstream choice for this test. Exact DNS
Forwarding labels can vary by EdgeOS version.

## 8. Connect a laptop directly to eth3

For the first test, connect a laptop directly to the EdgeRouter's `eth3`
port using an Ethernet cable.

Do not connect the test network to the production UniFi switch yet. A
direct connection makes troubleshooting easier and avoids accidentally
extending the test network into production.

Set the laptop's Ethernet adapter to obtain its IP address and DNS
server automatically (DHCP).

Open Command Prompt and run:

``` cmd
ipconfig /release
ipconfig /renew
ipconfig
```

A successful result should look similar to:

``` text
IPv4 Address:     192.168.3.50
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.3.1
```

The actual client address can be another address in the configured DHCP
pool. During the successful test, the laptop received `192.168.3.50`.

Check that the laptop address is in `192.168.3.x`, the subnet mask is
`255.255.255.0`, and the default gateway is `192.168.3.1`.

## 9. Test connectivity in layers

Run these tests from Command Prompt on the laptop connected to `eth3`.

### Test 1: Reach the EdgeRouter

``` cmd
ping 192.168.3.1
```

This checks communication between the laptop and its local gateway.

### Test 2: Reach an internet IP address

``` cmd
ping 1.1.1.1
```

A reply indicates the laptop can reach that external IP address. Some
internet hosts block ping, so a failed ping alone does not always prove
internet access is unavailable.

### Test 3: Test DNS directly, bypassing the EdgeRouter DNS forwarding

``` cmd
nslookup google.com 1.1.1.1
nslookup google.com 8.8.8.8
```

A successful result contains one or more IP addresses for `google.com`.
A timeout means the DNS query did not receive a response.

During testing, both direct queries returned valid IPv4 and IPv6
addresses. This confirmed that direct DNS queries to Cloudflare and
Google worked from the test laptop.

### Test 4: Test DNS through the EdgeRouter

After adding `eth3` to DNS Forwarding, run:

``` cmd
ipconfig /flushdns
nslookup google.com
```

Do not specify `1.1.1.1` or `8.8.8.8` in this test. The laptop should
use its configured DNS server, `192.168.3.1`.

The successful result looked similar to:

``` text
Server:  UnKnown
Address:  192.168.3.1

Non-authoritative answer:
Name:    google.com
Addresses:  2404:6800:4005:80a::200e
            64.233.187.139
            64.233.187.138
            64.233.187.100
```

**Note:** `Server: UnKnown` is not necessarily an error. Windows may not
have a reverse-DNS name for the router's DNS address. The important
result is that `google.com` resolved to IP addresses rather than timing
out.

### Test 5: Test by hostname and browse

``` cmd
ping google.com
```

Then open websites in a browser, for example:

-   https://www.google.com
-   https://www.cloudflare.com

Some servers do not respond to ping. Actual browser access is an
additional check.

## 10. DNS troubleshooting encountered

Initially, the laptop received an IP address and gateway from DHCP, but
this command timed out:

``` cmd
nslookup google.com
```

The output showed DNS requests timing out against `192.168.3.1`.

Troubleshooting:

1.  Test DNS directly against Cloudflare with
    `nslookup google.com 1.1.1.1`.

2.  Test DNS directly against Google with `nslookup google.com 8.8.8.8`.

3.  Both direct tests returned valid IP addresses. Direct external DNS
    queries were working.

4.  Add `eth3` to the EdgeRouter DNS Forwarding listening interfaces,
    retaining existing interface entries.

5.  Flush the Windows DNS cache:

    ``` cmd
    ipconfig /flushdns
    ```

6.  Test again:

    ``` cmd
    nslookup google.com
    ```

After these steps, the query through `192.168.3.1` returned valid
addresses. Pings also worked, and the laptop was able to browse the
internet.

The cache flush clears cached DNS information on Windows. The successful
result followed the DNS forwarding change and cache flush; the test does
not establish that the cache flush alone fixed the router configuration.

## 11. Final working configuration

  Item                      Value / result
  ------------------------- -----------------------------------------------------
  Router                    Ubiquiti EdgeRouter 6P
  EdgeOS version            Updated from `1.10.7` to `1.10.11` before this work
  WAN interface             `eth0`
  Existing production LAN   `eth1`
  New test interface        `eth3`
  `eth3` router address     `192.168.3.1/24`
  Test subnet               `192.168.3.0/24`
  DHCP                      Enabled for the test subnet
  Example DHCP pool         `192.168.3.100`--`192.168.3.200`
  DHCP gateway              `192.168.3.1`
  DHCP DNS server           `192.168.3.1`
  Source NAT rule           `NAT-LAN3`
  NAT outbound interface    `eth0`
  NAT translation           Masquerade
  NAT source network        `192.168.3.0/24`
  DNS forwarding listener   `eth3` added
  Laptop address observed   `192.168.3.50`
  Laptop gateway observed   `192.168.3.1`
  Direct DNS tests          Cloudflare and Google succeeded
  DNS forwarding test       Succeeded
  Internet browsing         Succeeded

### Successful outcome

A laptop connected directly to `eth3` received the expected IP
configuration, resolved `google.com` through the EdgeRouter DNS
forwarding service, and accessed websites.

The existing production network on `eth1` was intentionally left
unchanged during this process.

## 12. What has not been completed

The following items are outside the scope of this guide and must not be
assumed to be working:

-   Stormshield SN310 configuration.
-   Stormshield firewall policies.
-   Firewall isolation between the `192.168.3.0/24` test network and the
    production LAN.
-   UniFi VLAN configuration.
-   A new UniFi SSID associated with a VLAN.
-   Connecting the test network to the production UniFi switch.
-   Long-duration stability testing.
-   Testing inbound connections, VPNs or other services that can be
    affected by NAT.

Although the two LANs have different IP subnets, this guide does not
prove that traffic between them is blocked. If isolation is required,
appropriate EdgeRouter firewall policies must be reviewed and tested
before production use.

The test also uses the same ISP connection through `eth0`; it is not an
independent WAN connection.

## 13. Safety checklist for repeating this setup

-   [ ] Back up the EdgeRouter configuration.
-   [ ] Record existing interface, DHCP, NAT and firewall settings.
-   [ ] Confirm `eth3` is independent of the production switch/bridge.
-   [ ] Do not change `eth0` or `eth1`.
-   [ ] Do not replace existing production DHCP or NAT rules.
-   [ ] Do not remove existing DNS forwarding interfaces.
-   [ ] Do not use a setup wizard that may replace the current
    configuration.
-   [ ] Test with a laptop connected directly to `eth3`.
-   [ ] Confirm DHCP, gateway, direct DNS, forwarded DNS and browser
    access.
-   [ ] Keep the Stormshield disconnected until the standalone `eth3`
    test is complete.

## 14. Networking terms explained

  -----------------------------------------------------------------------
  Term                                Plain-language explanation
  ----------------------------------- -----------------------------------
  WAN                                 The router's connection toward the
                                      internet provider

  LAN                                 A local network used by computers
                                      and other devices

  Interface / port                    A physical or logical network
                                      connection on the router

  IP address                          An address identifying a device on
                                      a network

  Subnet                              A group or range of IP addresses
                                      belonging to a network

  `/24`                               A subnet size commonly using mask
                                      `255.255.255.0`

  Gateway                             The router address a device uses to
                                      reach other networks

  DHCP                                Automatically assigns network
                                      settings to devices

  DNS                                 Translates names such as
                                      `google.com` into IP addresses

  DNS forwarding                      The router receives DNS requests
                                      and sends them to an upstream DNS
                                      server

  NAT                                 Translates private network
                                      addresses when traffic goes out to
                                      another network

  Masquerade                          A type of source NAT that uses the
                                      outbound interface's address

  VLAN                                A way to separate networks
                                      logically while using shared
                                      switching equipment

  Firewall policy                     Rules that allow or block network
                                      traffic
  -----------------------------------------------------------------------

## Final note

The safest approach is to make one change at a time, test it, and
preserve the working production configuration. In this project, the
`eth3` test network was made operational without intentionally changing
the existing `eth1` production path. Keep this working state as a
known-good baseline before proceeding to the Stormshield SN310.
