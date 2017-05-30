### Logical Switch Resource Definition
````
resource "nsxv_logical_switch" "lsInst" {
  name="Logical Switch Name"
  scope_id="VDN Scope ID"
  description="Description for the Logic Switch"
  tenant_id="Tenant ID"
  control_plane_mode="Logical Switch configuration for L2 transport"
  guest_vlan_allowed="Bool value indicating vlan tagging for vNICs/Ports on the Logical Switch"
}
````

***


### Defined attributes

1. **name**  : Mandatory
2. **scope_id** : Mandatory
3. **description** : Optional
4. **tenant_id** : Optional
5. **control_plane_mode** : Optional : default value - UNICAST_MODE : Choice { "UNICAST_MODE", "MULTICAST_MODE", "HYBRID"}
5. **guest_vlan_allowed** : Optional : Default value - true


***

### Computed attributes

1. **network_label** - vSphere equivalent port group name. This computed value serves network label to boot VMs
2. **virtual_wire_id** - NSX object ID for Logic switch (Virtual Wire)

***

### Example
````
resource "nsxv_logical_switch" "LS1" {
  name = "Web Network"
  scope_id = "vdnscope-3"
  description = "Network for Web tier"
  tenant_id = "Super Market"
  control_plane_mode = "UNICAST_MODE"
  guest_vlan_allowed = true
}
````