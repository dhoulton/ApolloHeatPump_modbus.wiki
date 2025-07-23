# Apollo Heat Pump configuration for Home Assistant

[Apollo Heat Pumps](https://apolloheatpumps.com/) sells air-source heat pumps for a DIY audience. The HP comes with an EW11 modbus/ethernet translator that sends HP data to a remote server, which in turn enables status monitoring and control via a phone app (Heat Pump Mate).

The EW11 comes configured in a way that is invisible to the Home Assistant ModBus integration, but can be configured so as to be visible.

## Configuring EW11 for Home Assistant

My EW11 lives at a static IP address of ??:??:??:54 - YMMV. It's important that it's a static IP because you'll need to put it in your HA modbus config file. Point your browser at that address and you should see a login prompt. After some trial & error I decoded the default login/pw to be admin/admin. It comes from Apollo already configured for remote data logging. Preserve that default setup by making a backup on the 'OTHERS' tab before making any changes. The phone app does not co-exist with HA integration, and it's useful to be able to toggle back to the phone app on occasion.

1. The first change to make is on the **SERIAL PORT SETTINGS** tab. Change the protocol from **None** to **Modbus**. This is what my setup looked like after this change.

![Serial port setup with protocol changed to 'modbus'](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/EW11_setup/EW11_serial_modbus.PNG)

2. There's a larger change to make on the **COMMUNICATION SETTINGS** tab. The interface allows you to define multiple setups here, but I eventually discovered that leaving the existing **netp** setup in place caused lots of errors and slow updates in HA. Either modify the existing setup or delete it and start from a blank page, creating the setup shown here.

![Communication setup for modbus over TCP](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/EW11_setup/EW11_comms_modbus.PNG)

3. Once again save the config for easy toggling back & forth between phone app and Home Assistant. That's it for the EW11, it should now be visible to HA.





## Config files and other hints for communicating with Heat Pump via the ModBus HA Integration 