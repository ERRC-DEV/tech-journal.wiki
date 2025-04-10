In order to add a VLAN to a router, you need to enter the VLAN database in the config and then enter a Number and a Name for the VLAN. This is the same as adding it to a switch

To connect back to the switch, you need to reconfigure the sub-interfaces

enter the cli and make sure it says Router#

**Enter the following commands:**

`config t`

`interface FastEthernet[X]/0.[VLAN NUMBER]`

`no encapsulation dot1Q [VLAN NUMBER] native`

`encapsulation dot1Q [VLAN NUMBER]`

`ip address [DEFAULT GATEWAY ADDRESS] [SUBNET MASK]`