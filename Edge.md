### Edge Resource Definition

```
resource "nsxv_edge" "edge1" {
    type = "Type of the Edge. gatewayServices or distributedRouter" 
    name = "Edge Name"
    description = "Description for the Edge"
    tenant_id = "Tenant ID" 
    folder = "folder"
    appliances = {
        size = "compact" # Optional
        appliance = {
            resource_pool_id = "Resource Pool Id"
            datastore_id = "Datastore Id"             
        }
    }
}
```

***

### Defined attributes

1. **type** : Mandatory : gatewayServices or distributedRouter
2. **name** : Optional
3. **description** : Optional
4. **tenant_id** : Optional
5. **folder** : Optional
6. **appliance** : Mandatory
7. **resource_pool_id** : Mandatory
8. **datastore_id** : Mandatory

***

### Example

```
resource "nsxv_edge" "edge1" {
    type = "gatewayServices" 
    name = "Edge_Gateway_Services"
    description = "Created for DHCP" 
    tenant_id = "Terraform Provider" 
    appliances = {
        size = "compact" 
        appliance = { 
            resource_pool_id = "resgroup-6" 
            datastore_id = "datastore-1"         
        }
    }
}
```