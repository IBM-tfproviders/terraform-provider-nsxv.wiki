### Edge DLR Resource Definition

```
 resource "nsxv_edge_dlr" "dlr" {
        edge_id = "Edge Id"
        interface {
                name    = "Name of Interface"
                ip = "IP Address"
                mask = "Subnet Mask"
                logical_switch_id = "Logical Switch Id/Virtual Wire Id
        }
 }
```
***

### Defined attributes
1. **edge_id** : Mandatory
2. **interface.name** :  Mandatory
3. **interface.ip** :  Mandatory
4. **interface.mask** : Mandatory
5. **interface.logical_switch_id** : Mandatory

***
### Example
```
  resource "nsxv_edge_dlr" "dlr" {
        edge_id = "edge-327"
        interface {
                name    = "intf1"
                ip = "10.10.10.1"
                mask = "255.255.255.0"
                logical_switch_id = "virtualwire-210"
        }

        interface {
                name    = "intf2"
                ip = "20.20.20.1"
                mask = "255.255.255.0"
                logical_switch_id = "virtualwire-211"
        }
}
```
