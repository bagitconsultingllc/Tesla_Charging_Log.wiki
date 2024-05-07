# Tesla Charging Log Spreadsheet

This spreadsheet keeps track of your charging statistics. It attempts to be more accurate and keep a better record than the Tesla app.

## Summary Tab

Monthly summary of statistics.

![summary_tab](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/dacb79e8-c902-4d14-b944-7e397118ce48)

## Charge\_Calculator Tab

Set the number of miles and the Odometer reading, check the Home or Other option box. The home rate is determined by the values on the Hidden Rate sheet. The other rate allows you to fill in any other value. Press either the "Hour Charge" or "Percentage Charge" buttons to record a row in the monthly spreadsheet. I have used the other box with zero rates to reflect free super charging during the first six months of ownership. On the first time you use the log in a new month, the spreadsheet will generate a new monthly sheet and insert a new row in the Summary Tab for the new month. Use the "Clear Current Row" button to remove a row recorded today from the monthly log Tab.

Originally, I was charging the car at home. I had the charge start time set for 9:00 PM because that is when the cheaper electric rates cut in for my utility (Ameren). I started using my free super charging, so I charge mostly during the day. I added a charge start time field to the charge calculator screen to accomidate starting the charge at any time. This field is set by default to 9:00 PM. You can change it and push either the "hour charge" or "percent charge" buttons. The start time will be set to the correct value on the log sheet. Once the start time is set on the log sheet, it will revert to the 9:00 PM default. 

![charge_calculator_tab](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/8b8af74a-f1b3-43d2-85bb-c7cd6dc2566b)

## Charge\_Calculator Tab (Hidden Columns – Configuration and Settings)

Configuration and Settings are recorded in Hidden columns in the Charge Calculator Tab.

I had a real issue determining Kw of charging per hour. In the first calculation, I took the maximum number of miles and the maximum kwh for the entire battery pack and tried to use that to calculate the kw per hour. In the second calculation, I multiplied volts by amps to get kw. Both of these calculations gave me too low an estimate for kwh when charging. I bought a watt meter from Amazon and determined the kwh for a charging session and just divided the numbers to get the value that is much higher than expected but gives a useful estimate. That third value is what is used in to calculate kwh.

The app drops charging statistics after 31 days or a year. It doesn't give you any other options. I recommend using a Watt meter to track your electricity usage. Or you just don't know how much you are using.

![configuration_settings_hidden_cells](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/35f66e1e-42fd-4360-9764-9a87d9a7d836)

## Cell Names

These are the cells that have names referenced in formulas.

![cell_names](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/232aeb44-4f03-4925-a237-c761383e367e)

## Charging\_Log-yyyy-m Tab

This is the layout of the monthly log sheet. When I was filling this out manually, the green rows were those that I needed to fill in before starting charging and the red ones were the ones I couldn't fill out until charging was done. The green rows should be correct. The red rows should be reviewed after the charge is finished. The values out of the charge calculator are estimates and should be correct but may not match the values in the app every time. The blue columns are formulas and should never be touched.

![charging_log_tab](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/98f72214-6f3b-44db-a2bc-bc0a99fa3322)

## Charging\_Log-yyyy-m Tab (Hidden Columns)

These columns perform some intermediate calculations to make the formulas simpler.

![charging_log_hidden_cells](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/de616cfc-4c8f-410a-8dad-7f2537f07ac6)

## License Terms Tab

The MIT Open Source license allows any use of the spreadsheet as long as the copyright and license information is distributed along with the spreadsheet.

![license_tab](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/56d2ce6f-882d-430f-b74c-0f20945ab95b)

## Release Notes Tab

This page shows features added in each release of the spreadsheet.

![version_history_tab](https://github.com/bagitconsultingllc/Tesla_Charging_Log/assets/158067829/226300f6-a392-4356-90f2-2fc5508d2410)

## License Terms

MIT LICENSE

Copyright 2024 BAG IT Consulting, LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Contact Information

Any questions or issues? Email [bagitconsultingllc@gmail.com](mailto:bagitconsultingllc@gmail.com).

