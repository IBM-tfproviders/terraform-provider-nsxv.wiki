Edge DLR Resource Definition

 resource "nsxv_edge_dlr" "dlr" {
        edge_id = "Edge Id"
        interface {
                name    = "Name of Interface"
                ip = "IP Address"
                mask = "Subnet Mask"
                logical_switch_id = "Logical Switch Id/Virtual Wire Id
        }
 }
