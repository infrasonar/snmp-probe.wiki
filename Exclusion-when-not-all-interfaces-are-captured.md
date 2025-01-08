By default, InfraSonar does not capture all interfaces to excluded short-lived ones, which otherwise would create many unwanted time series.

This is a copy from the `interfaces.py` code which is a good explanation for which interfaces will be excluded unless all interfaces are captured:

```python
# Interfaces where the type is one ot the following will be excluded unless
# "include all".
ExcludedIfTypes = (
    'ieee80211',
    'l3ipvlan',
    'l2vlan',
)

# Interfaces where the description starts with one of these words will be
# excluded unless "include all".
ExcludedIfDescStartsWith = (
    'veth',
    'nu',
    'vnet',
    'virbr',
)

# Interfaces where the description contains one of these words will be
# excluded unless "include all".
ExcludedIfDescContains = (
    'vif',
    'stackport',
    'internal-data',
    'cplane'
)

# Interface names with a match will be excluded unless "include all".
ExcludeIfMatch = (
    re.compile('^docker[0-9a-f]{7}$'),
    re.compile(r'^tap[0-9]+\.[0-9]+$'),
)

# Address and prefixes matching these prefixes will filtered unless include all
ReservedAddresses = (
    '00:00:01:00:00:01',    # Problematic XEROX CORPORATION MACs
    '00:00:01',             # Cisco ASA virtual MACs
    '01:00:01',
    '00:01:00:00:00:01',
    '00:08:e3',             # Cisco unicast
    '00:21:00:00:00:22',
    '00:13:00:00:00:14',
    '00:0f:b7:48:48',
    '00:16:00:00:00:16',
    '00:00:15:00:00:00',
    '00:15:00:00:00:15',
    '00:14:00:00:00:14',
    '00:14:00:00:00:15',
    '00:01:00:00:00:01',
    '00:21:00:00:00:21',
    '00:21:00:00:00:22',
    '7a:77:00:00:00:0',
    '00:00:03:00:00:00',
    '00:00:05:00:00:00',
    '00:08:e3:ff:fc:28',   # Problematic Cisco MACs
    '00:08:e3:ff:fd:90',
    '02:00:4c:4f:4f:50',
    '02:50:f2:00:00:01',
    '00:25:b5:00:00:0f',
    '00:25:b5:00:00:1f',
    '00:18:18:16',
    '12:00:00:00:00:00',
    '54:10:ec',            # Microchip
    '00:90:fa',            # Emulex
    'cc:4e:24',            # PCS
    '00:90:8f',            # Audio codes
    '38:90:a5:be',         # Threat Defense
    'b4:0c:25:e',          # Palo Alto Firewall HA
    '00:1b:17:00',
    'ba:db:ad',            # Palo Alto VMware interface
    '00:a0:c9:00:00:00',   # Firepower
    '00:13:00:00:00:13',   # Problematic LLDP chassis ID
    '00:00:00',            # ARP
    '01:00:00:00:00',
    '01:00:5e',            # Used for IPV4 Multicast and MLPS Multicast
    '33:33',               # Reserved for IPV6 Multicast
    '02:00:4c:4f:4f:50',   # Microsoft Loopback adapter`
    '20:41:53:59:4e:ff',   # RAS
    '00:22:bd:f8:19:ff',   # Cisco ACI
    '00:0b:ca:fe:00:00',   # Avaya/Xen
    '02:00:00',            # Common default
    '02:00:01',
    '00:00:03',            # Problematic Cisco ASA mac
    '00:07:b4:00',         # GLBP
    '00:09:0f:09',         # Fortinet HA
    '00:10:db:ff:10',      # Internal interfaces for Juniper
    '02:42:ac:11',         # Docker
    '00:ff:c2:f3:cb:94',   # Windows
    '1e:8e:39:50:50:05:05:69:00',  # VMware PVSCSI Controller
    'c8:4f:86:fc:00',      # Sophos virutal HA MAC
    '02:0f:00:0b:98',      # Sophos virutal HA MAC
)
```