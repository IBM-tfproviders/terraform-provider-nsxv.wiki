### Edge DHCP Resource Definition

```
resource "nsxv_edge_dhcp" "dhcp1" {
    edge_id = "Edge Id" 
    portgroup = "Portgroup Id or Virtual wire Id"
    cidr= "CIDR"
    default_gw = "Default Gateway" 
    ip_range = "IP Range to configure DHCP" 
}
```
***

### Defined attributes
1. **edge_id** : Mandatory
2. **portgroup** : Mandatory
3. **cidr** : Mandatory
3. **default_gw** : Optional
4. **ip_range** : Optional

***

### Example
```
resource "nsxv_edge_dhcp" "dhcp1" {
    edge_id = "edge-12" 
    portgroup = "virtualwire-3"
    cidr= "10.10.10.0/24" 
    default_gw = "10.10.10.1"
    ip_range = "10.10.10.3-10.10.10.250"
}

```