# Apollo Heat Pump configuration for Home Assistant

[Apollo Heat Pumps](https://apolloheatpumps.com/) sells air-source heat pumps for a DIY audience. The HP comes with an EW11 modbus/ethernet translator that sends HP data to a remote server, which in turn enables status monitoring and control via a phone app (Heat Pump Mate).

The EW11 comes configured in a way that is invisible to the Home Assistant ModBus integration, but can be configured so as to be visible.

## Configuring EW11 for Home Assistant

I use a static IP address for my EW11 at ??:??:??:54. That's not important for anyone else, just a note to myself. After some trial & error, I deciphered the default login+pw to be admin/admin. It comes from Apollo already configured for remote data logging. Preserve that setup by making a backup on the 'OTHERS' tab before making any changes. The phone app does not co-exist with HA integration, and it's useful to be able to toggle back to the phone app on occasion.




## Config files and other hints for communicating with Heat Pump via the ModBus HA Integration 