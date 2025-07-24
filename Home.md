# Apollo Heat Pump configuration for Home Assistant

[Apollo Heat Pumps](https://apolloheatpumps.com/) sells air-source heat pumps for a DIY audience. My (2023 model) heat pump comes with a Carel control pad, which speaks modbus protocol. The HP also comes with an EW11 modbus/ethernet translator that sends HP data to a remote server, which in turn enables status monitoring and control via a phone app, [Heat Pump Mate](https://play.google.com/store/apps/details?id=com.fantastic.mate&hl=en). The EW11 comes configured in a way that is invisible to the Home Assistant ModBus integration, but it can be configured so as to be visible.

## Configuring EW11 for Home Assistant

My EW11 lives at a static IP address of ??:??:??:54 - YMMV. It's important that it's a static IP because you'll need to put it in your HA modbus config file. Point your browser at that address and you should see a login prompt. After some trial & error I decoded the default login/pw to be admin/admin. It comes from Apollo already configured for remote data logging. Preserve that default setup by making a backup on the **OTHERS** tab before making any changes. The phone app does not co-exist with HA integration, and it's useful to be able to toggle back to the phone app on occasion.

1. The first change to make is on the **SERIAL PORT SETTINGS** tab. Change the protocol from **None** to **Modbus**. This is what my setup looked like after this change.

![Serial port setup with protocol changed to 'modbus'](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/EW11_setup/EW11_serial_modbus.PNG)

2. There's a larger change to make on the **COMMUNICATION SETTINGS** tab. The interface allows you to define multiple setups here, but I eventually discovered that leaving the existing **netp** setup in place caused lots of errors and slow updates in HA. Either modify the existing setup or delete it and start from a blank page, creating the setup shown here.

![Communication setup for modbus over TCP](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/EW11_setup/EW11_comms_modbus.PNG)

3. Once again save the config for easy toggling back & forth between phone app and Home Assistant. That's it for the EW11, it should now be visible to HA.

## Config files and other hints for communicating with Heat Pump via the ModBus HA Integration 

If you're reading this I'll assume you're familiar with Home Assistant integrations and configuration. The [modbus integration](https://www.home-assistant.io/integrations/modbus) is only configurable via yaml code - at least there's no UI config method that I'm aware of. The configuration itself is long, so I'd definitely recommend keeping it in a separate config file. That's what I've done, and my config file is in this repo as **[modbus.yaml](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/modbus.yaml)**, which is then pulled in to the main **configuration.yaml** with a `modbus: !include modbus.yaml` line.

At the top of the modbus.yaml file is the line `host: X.X.X.X`, which you must modify with your EW11 static IP. There are multiple tweaking parameters in the [modbus integration](https://www.home-assistant.io/integrations/modbus), and my config file just shows the set that I landed on. Feel free to experiment.

My [modbus.yaml](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/modbus.yaml) contains a subset of the available registers in the Apollo heat pump. They are divided among Coil registers (on/off, read/write), Discrete registers (on/off status, read-only), and Holding registers (16/32 bit, read/write). Where it makes sense the modbus registers are configured as HA switches, and otherwise as HA sensors. Most of the switches include a `verify:` key, which means they are read back after being set to verify the change was successful. All of the writeable registers are also controllable via a HA Developer Tools Action, `Modbus: Write coil` for 1-bit registers or `Modbus: Write register` for larger holding registers.

The raw modbus data needed to decode the Apollo HP registers was provided to me by a friendly Apollo tech, and is included here in [PDF](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/Carel%20Modbus.pdf) and [XLSX](https://github.com/dhoulton/ApolloHeatPump_modbus/blob/main/Carel%20Modbus.xlsx) formats. Note that the translation can be problematic, though sometimes entertaining. What do you think the `Noble Character` register represents? 
