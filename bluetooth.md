# bluetooth control
### turn bluetooth on 
`systemctl start bluetooth`

### turn bluetooth off 
`systemctl stop bluetooth`

### restart bluetooth
`systemctl restart bluetooth`

### scan for bluetooth devices
`hcitool scan`

### connect to bluetooth device
`bluetoothctl`

`agent on`

`scan on  # wait for your device's address to show up here`

`scan off`

`trust MAC_ADDRESS`

`pair MAC_ADDRRESS`

`connect MAC_ADDRESS`