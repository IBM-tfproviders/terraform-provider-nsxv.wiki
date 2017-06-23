### Edge DLR Resource Definition

```
 resource "nsxv_edge_dlr" "dlr" {
        edge_id = <"Edge Id">
        interface {
                name    = <"Name of Interface">
                ip = <"IP Address">
                mask = <"Subnet Mask">
                logical_switch_id = <"Logical Switch Id/Virtual Wire Id">
        }
 }
```
***

### Defined attributes
1. **edge_id** - (Mandatory) Edge Id to which DLR Interfaces to be added.
2. **interface.name** -  (Mandatory) Name of the Interface to be added.
3. **interface.ip** -  (Mandatory) IP Address of the Interface*
4. **interface.mask** - (Mandatory) Subnet Mask for the IP address added.
5. **interface.logical_switch_id** - (Mandatory) Logical Switch ID of the Network where the Interface is connected. 

 * This IP address is the gateway IP of Subnet available in the network specified by logical_switch_id.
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
