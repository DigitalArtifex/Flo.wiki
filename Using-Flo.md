# First Run

When Flo notices it is being run for the first time, it will scan all accessible users' home directories for Klipper instances that match the `printer_data#` naming convention. It will ask for confirmation before adding each found instance. If you have a number of instances, this may take a few moments before Flo opens.

# Adding a new printer

## Instance Details
![alt text](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/new_printer.png)

* `Name` Name to use when referencing the instance in the application
* `Host Address` Web address of the Klipper instance (http://localhost for local instances)
* `Port` Web port of the Klipper instance
* `Insance Location` Absolute directory of the Klipper Instance. For local instances this is required. Blank for remote connections.
* `API Key` API key for communicating with remote instances outside of the local network
* `Profile Color` Color to use when referencing the instance in graphs

## Power Details
![alt text](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/new_printer_profile.png)

It is optionally possible to track the power usage of the instance by setting the maximum watts of each component in their respective fields