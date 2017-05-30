# NSXv Provider

````` 
provider "nsxv" {
  user           = "NSX USER ID"
  password       = "NSX PASSWORD"
  nsx_manager_uri = "https://NSX_IP_ADDRESS"
  # if you have a self-signed cert
  allow_unverified_ssl = true
}
`````






