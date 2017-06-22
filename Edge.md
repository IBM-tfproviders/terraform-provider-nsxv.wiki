## Edge Resource Definition

This resource can be used to create update and delete Edge in NSX environment.

```
resource "nsxv_edge" "NameOfResource" {
    type = <"Type of the Edge">
    name = <"Edge Name">
    description = <"Description of this Edge">
    tenant_id = <"Tenant ID"> 
    folder = <"Folder Name">
    appliances = {
        size = <"Size of the Appliance">
        appliance = {
            resource_pool_id = <"Resource Pool Id">
            datastore_id = <"Datastore Id">
        }
    }
}
```

***

### Attribute Definition

* **type** - (Mandatory) Type of the Edge to be created. Supported Values: `gatewayServices` and `distributedRouter`.
Default value `gatewayServices`.
* **name** - (Optional) Name of the Edge which is created.
* **description** - (Optional) Description of the Edge.
* **tenant_id** - (Optional) Tenant ID  
* **folder** - (Optional) Name of the Folder under which Edge is created.
* **appliances** - (Mandatory) Configures Appliances properties.

The `appliances` block supports
* **size** - (Optional) Size of the Appliance to be created. Supported Values: `compact`, `large`, `quadlarge` and `xlarge`. Default value `compact`.
* **appliance** - (Mandatory) Configures each Appliance properties.

The `appliance` block supports
* **resource_pool_id** - (Mandatory) Id of the Resource Pool in which to launch the Appliance.
* **datastore_id** - (Mandatory) Datastore for the Appliance disk.
* **edge_id** - (Computed) ID of the edge service instance.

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