## NSXv Provider

````` 
provider "nsxv" {
  user           = "NSX USER ID"
  password       = "NSX PASSWORD"
  nsx_manager_uri = "https://NSX_IP_ADDRESS"
  # if you have a self-signed cert
  allow_unverified_ssl = true
}
`````

## Resources

1.  [Logical Switch](https://github.com/IBM-tfproviders/terraform-provider-nsxv/wiki/Logical-Switch-(-Network-Virtual-Wire-))
2. [Edge](https://github.com/IBM-tfproviders/terraform-provider-nsxv/wiki/Edge)
3. [Edge DHCP](https://github.com/IBM-tfproviders/terraform-provider-nsxv/wiki/Edge-DHCP)
4. [Edge DLR](https://github.com/IBM-tfproviders/terraform-provider-nsxv/wiki/Edge-DLR)


