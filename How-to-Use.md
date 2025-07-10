The Filament Cost Calculator is intended to be relatively simple to use, but this document serves as a quick breakdown of the application.

![image](https://github.com/user-attachments/assets/96e64844-c785-4e7d-a731-e2a843b9f9d9)

### Menu Bar
The menu bar has two selections: Settings and Refresh.

#### Settings

![image](https://github.com/user-attachments/assets/cc2856d9-8da5-4a16-a638-aeb03a69a471)


The Setting button opens a dialog window where you can set custom filament amounts per kilogram, your "premium hourly price", and your "offtime Hourly Price".

The default filament prices are the official Elegoo store prices for their Regular and Matte PLA, but these can be replaced with your own custom prices.

The hourly price is the cost of your time. I consider the "Premium Time" to be when I am near the machine and can switch out prints. Offtime is when I'm sleeping, at work, or otherwise not near the printer, and can prioritize longer prints.

#### Refresh
The Refresh button will remove any data from the form and refresh the variables like Filament Cost and hourly price with the saved information.

### Main
Below the menu bar is a dropdown of the Filament Cost per Kilogram. This list is pulled from the custom amounts as created in the settings.

Then, enter the amount of grams the print will take in the corresponding text box.

Anywhere it says time, the program is looking for _number_ h _number_ m, e.g. - 3h27m, meaning 3 hours, 27 minutes. If no "h" is in the box, the system defaults to minutes. The "m" is completely optional, as "1h30m" = "1h30" = "90m" = "90". The program will parse it al the same way.

Check the "Printed at Work/Sleep" box if you would like to use the secondary, offtime hourly cost instead of the primary premium hourly cost.
