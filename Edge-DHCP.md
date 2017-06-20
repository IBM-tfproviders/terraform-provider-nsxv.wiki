### Edge DHCP Resource Definition

```
resource "nsxv_edge_dhcp" "dhcp1" {
    edge_id = "edge-1" # Mandatory

    logical_switch {
        id = "virtualwire-1"

        subnet  {
            cidr = "1.2.3.0/24" # Mandatory
            default_gw = "1.2.3.1" # Optional
            ip_pool = ["1.2.3.100-1.2.3.200","1.2.3.201-1.2.3.250"] # Optional
        }
    }
}
```
***

### Defined attributes
1. **edge_id** : Mandatory
2. **logical_switch** : Mandatory
3. **cidr** : Mandatory
3. **default_gw** : Optional
4. **ip_range** : Optional

***

### Example
```
resource "nsxv_edge_dhcp" "dhcp1" {
    edge_id = "edge-1" # Mandatory

    logical_switch {
        id = "virtualwire-1"

        subnet  {
            cidr = "1.2.3.0/24" # Mandatory
            default_gw = "1.2.3.1" # Optional
            ip_pool = ["1.2.3.100-1.2.3.200","1.2.3.201-1.2.3.250"] # Optional
        }
    }
}
```