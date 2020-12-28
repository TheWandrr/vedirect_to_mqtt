# VE.Direct to MQTT Bridging Service

This is a service for bridging Victron Energy's VE.Direct protocol to MQTT.  Written for the Raspberry Pi 3B+ and the Victron BMV-702.  With enough interest and the help of others, this may be expanded to interface with other devices in the same family.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

Requires mosquitto runtime and development libraries (websockets not used)

	> sudo apt-get update
	> sudo apt-get upgrade
	> sudo apt-get install mosquitto
	> sudo apt-get install libmosquitto-dev
	> sudo apt-get install mosquitto-clients

Ensuring that the mosquitto MQTT broker is functioning properly is beyond the scope of this document.  There are plenty of other resources, but do make sure it's woring before proceeding.

### Installing

On a Raspberry Pi 3B+, make sure to disable the serial shell using the configuration tool [Interface Options --> Serial, enable the port but not the shell].  The installation script will copy the executable and start as a service.

	> sudo raspi-config

Connect the Raspberry Pi's serial port with the device's VE.Direct port.  MAKE SURE THE VOLTAGES ARE COMPATIBLE.  VE.Direct ports are not all the same voltage!  The BMV-702 uses 3.3V so this works with the Raspberry Pi's voltage.

    Raspberry Pi            VE.Direct
      GND                     GND
      Rx                      Tx
      TX                      Rx

Get a copy of the project, build and install it

	> cd ~
	> git clone https://github/com/TheWandrr/vebus_to_mqtt
	> cd vebus_to_mqtt
	> sudo make install	

Use the mosquitto_sub tool to verify that MQTT data is being published.  You could also use anything else that subscribes to a MQTT broker, like a smartphone app.

	> mosquitto_sub -t 'bmv/#' -v

You should see something like the following repeating at about 1-2 second intervals:

	bmv/hex/soc 80.00
	bmv/hex/main_voltage 13.00
	bmv/hex/consumed_ah -40.00
	bmv/hex/current_coarse -10.00
	bmv/text/max_discharge -100.000
	bmv/text/last_discharge -40.000
	bmv/text/average_discharge -30.000
	bmv/text/num_cycles 10
	bmv/text/num_full_discharge 0
	bmv/text/cumulative_ah -1000.000
	bmv/text/min_voltage 12.000
	bmv/text/max_voltage 14.400
	bmv/text/time_since_full_charge 14400
	bmv/text/num_auto_sync 10
	bmv/text/num_low_volt_alarm 0
	bmv/text/num_high_volt_alarm 0
	bmv/text/energy_discharged 12.000
	bmv/text/energy_charged 14.000
	bmv/text/id 0
	bmv/text/main_voltage 13.000
	bmv/text/current_fine -10.000
	bmv/text/power -130
	bmv/text/consumed_ah -40.000
	bmv/text/soc 80.000
	bmv/text/ttg 600
	bmv/text/alarm_state 0
	bmv/text/relay_state 0
	bmv/text/alarm_reason 0
	bmv/text/sw_version 300
	bmv/text/max_discharge -100.000
	bmv/text/last_discharge -40.000
	bmv/text/average_discharge -30.000
	bmv/text/num_cycles 10
	bmv/text/num_full_discharge 0
	bmv/text/cumulative_ah -1000.000
	bmv/text/min_voltage 12.000
	bmv/text/max_voltage 14.400
	bmv/text/time_since_full_charge 14400
	bmv/text/num_auto_sync 10
	bmv/text/num_low_volt_alarm 0
	bmv/text/num_high_volt_alarm 0
	bmv/text/energy_discharged 12.000
	bmv/text/energy_charged 14.000

You can control which of the HEX values are requested and published by modifying the array in the main source file and rebuilding.

    struct VEPeriodicRequest periodic_request_list[] = {
        { true, "soc", 3, 0 },
        { true, "current_coarse", 3, 0 },
        { true, "consumed_ah", 3, 0 },
        { true, "main_voltage", 3, 0 },
    };

## Contributing

## Versioning

## Authors

* **TheWandrr** - *Initial work* - [TheWandrr](https://github.com/TheWandrr)

See also the list of [contributors](https://github.com/TheWandrr/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments


