#### Logical Switch Resource Definition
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

#### Defined attributes
name- Mandatory
scope_id - Mandatory
description - Optional
tenant_id - Optional
control_plane_mode - Optional - defaults value - UNICAST_MODE
guest_vlan_allowed - Optional - Defaults value - true
