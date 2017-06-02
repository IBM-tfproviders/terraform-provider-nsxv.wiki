### Edge Resource Definition

```
resource "nsxv_edge" "edge1" {
    type = "Type of the Edge. gatewayServices or distributedRouter" 
    name = "Edge Name"
    description = "Description for the Edge"
    datacenter = "Datacenter Name" 
    tenant_id = "Tenant ID" 
    appliance = 
        resource_pool_id = "Resource Pool Id"
        datastore_id = "Datastore Id" 
        mgmt_interface = { 
            portgroup = "Portgroup Id or Virtual wire Id" 
            ip = "IP Address" 
            mask = "Net Mask" 
        }
    }
}
```

***

### Defined attributes

1. **type** : Mandatory : gatewayServices or distributedRouter
2. **name** : Optional
3. **description** : Optional
4. **datacenter** : Mandatory
5. **tenant_id** : Optional
6. **appliance** : Mandatory
7. **resource_pool_id** : Mandatory
8. **datastore_id** : Mandatory
9. **mgmt_interface** : Optional
10. **portgroup** : Mandatory for mgmt_interface
11. **ip** : Mandatory for mgmt_interface
12. **mask** : Mandatory for mgmt_interface

***

### Example

```
resource "nsxv_edge" "edge1" {
    type = "gatewayServices" 
    name = "Edge_Gateway_Services"
    description = "Created for DHCP" 
    datacenter = "Datacenter-2"  
    tenant_id = "Terraform Provider" 
    appliance = { 
        resource_pool_id = "resgroup-6" 
        datastore_id = "datastore-1" 
        mgmt_interface = { 
            portgroup = "virtualwire-3" 
            ip = "10.10.10.2" 
            mask = "255.255.255.0" 
        }
    }
}
```