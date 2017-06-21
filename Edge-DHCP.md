### Edge DHCP Resource Definition

```
resource "nsxv_edge_dhcp" "dhcp resource name" {
    edge_id = <"Edge Id">
    logical_switch {
        id = <"Portgroup Id or Virtualwire Id">
        subnet  {
            cidr = <"Cidr"> 
            default_gw = <"Gateway IP Address"> 
            ip_pool = <"List of IP Ranges">
        }
    }
}
```
***

## Defined attributes
* **edge_id** - (Mandatory) Edge Id in which DHCP configurations to be added.
* **logical_switch** - (Mandatory) Configures the DHCP properties.

The `logical_switch` block supports
* **id** - (Mandatory) Portgroup Id or VirtualWire Id.
* **subnet** - (Mandatory) Configures the interfaces of the Edge and DHCP IP Pools.

The `subnet` block supports
* **cidr** - (Mandatory) Cidr to configure the interface.

**Note**: `cidr` should contain minimum 4 IPs. One for Vnic of the Edge, one for `default_gw` and 2 IPs for the `ip_pool`
* **default_gw** - (Optional) Default Gateway IP Address.
* **ip_pool** - (Optional) IP Pool to be configured in DHCP.

***

**Note**:
Vnic of the Edge for a Logical Switch will be configured with an IP Address from the given subnet. This IP address will be calculated from the `cidr`, `defalut_gw` and `ip_pool` depending on the template parameters.
 
Template Parameters of subnet block
1. `cidr`, `default_gw` and `ip_pool` 
     *  `cidr` should contain both `default_gw` and `ip_pool`
     *  `default_gw` should not be part of the 'ip_pool`.  
     *  The first IP of the `ip_pool` is taken to configure the vnic of the Edge. Then the start IP of the `ip_pool` 
        will be moved to the next IP. 

2. `cidr` and `default_gw`
     * `cidr` should contain `default_gw`
     * The `ip_pool` is calculated from the `cidr` except the `default_gw`
     * The first IP of the `ip_pool` is taken to configure the vnic of the Edge. Then the start IP of the `ip_pool`
       will be moved to the next IP.

3. `cidr` and `ip_pool` 
     *  `cidr` should contain `ip_pool`
     *  The first IP of the `ip_pool` is taken to configure the `default gw and the second IP will be taken to 
        configure the vnic of the Edge. Then the start IP of the `ip_pool` will be moved to the next ip. 

4. `cidr`
     * The IP Pool is calculated from the `cidr`
     * The first IP of the `ip_pool` is taken to configure the `default_gw` and the second IP will be taken to 
       configure the vnic of the Edge. Then the start IP of the `ip_pool` will be moved to the next ip. 

### Example
Create a DHCP resource with the given `cidr`, `default_gw` and `ip_pool` 
```
resource "nsxv_edge_dhcp" "dhcpAll" {
    edge_id = "edge-1" 
    logical_switch {
        id = "virtualwire-1"
        subnet  {
            cidr = "1.2.3.0/24" 
            default_gw = "1.2.3.1" 
            ip_pool = ["1.2.3.100-1.2.3.200","1.2.3.211-1.2.3.250"] 
        }
    }
}
```
** default_gw = "1.2.3.1", Edge vnic ip = "1.2.3.100", ip_pool = ["1.2.3.101-1.2.3.200","1.2.3.211-1.2.3.250"]**

Create a DHCP resource with the given `cidr` and `default_gw`

```
resource "nsxv_edge_dhcp" "dhcpGwStartIP" {
    edge_id = "edge-1" 
    logical_switch {
        id = "virtualwire-1"
        subnet  {
            cidr = "1.2.3.0/24"
            default_gw = "1.2.3.1"
        }
    }
}
```
** default_gw = "1.2.3.1", Edge vnic ip = "1.2.3.2", ip_pool = ["1.2.3.3-1.2.3.254"]**

```
resource "nsxv_edge_dhcp" "dhcpGwEndIP" {
    edge_id = "edge-1" 
    logical_switch {
        id = "virtualwire-1"
        subnet  {
            cidr = "1.2.3.0/24"
            default_gw = "1.2.3.254"
        }
    }
}
```
** default_gw = "1.2.3.254", Edge vnic ip = "1.2.3.1", ip_pool = ["1.2.3.2-1.2.3.253"]**

```
resource "nsxv_edge_dhcp" "dhcpGwMidIP" {
    edge_id = "edge-1" 
    logical_switch {
        id = "virtualwire-1"
        subnet  {
            cidr = "1.2.3.0/24"
            default_gw = "1.2.3.150"
        }
    }
}
```
** default_gw = "1.2.3.150", Edge vnic ip = "1.2.3.1", ip_pool = ["1.2.3.2-1.2.3.149","1.2.3.151-1.2.3.254"]**

Create a DHCP resource with the given `cidr` and `ip_pool` 

```
resource "nsxv_edge_dhcp" "dhcp1" {
    edge_id = "edge-1" 
    logical_switch {
        id = "virtualwire-1"
        subnet  {
            cidr = "1.2.3.0/24"  
            ip_pool = ["1.2.3.100-1.2.3.200","1.2.3.211-1.2.3.250"] 
        }
    }
}
```
** default_gw = "1.2.3.100", Edge vnic ip = "1.2.3.101", ip_pool = ["1.2.3.102-1.2.3.200","1.2.3.211-1.2.3.250"]**

Create a DHCP resource with the given `cidr`

```
resource "nsxv_edge_dhcp" "dhcpCidr" {
    edge_id = "edge-1" 

    logical_switch {
        id = "virtualwire-1"

        subnet  {
            cidr = "1.2.3.0/24" 
        }
    }
}
```
** default_gw = "1.2.3.1", Edge vnic ip = "1.2.3.2", ip_pool = ["1.2.3.3-1.2.3.254"] **