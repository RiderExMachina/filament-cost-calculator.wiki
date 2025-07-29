## Filament Cost Calculator

### Main Window
The main window is made up of two separate areas; the main calculation variables and extra variables.

The main variables are the Filament Cost per Kilogram, the grams used in the print, and the time it takes to print.

The primary calculation takes the price per kilogram (PPKG), converts it into a price per gram (PPG), and then multiplies the PPG by the print weight (PW). Since time is also a factor, it also adds the time of print (TTP) and calculates the price based on a user-set "offtime" (OTP) and "premium time" (PTP) price.

In essence, the core calculation looks like this:

    WEIGHT = (PPKG/1000) * PW
    TIME = (PTP || OTP) * TTP
    COST = WEIGHT + TIME


Other factors, such as multiple printers or if there are any development or assembly costs that may need to be recouped, can be set under the Extras section. By default, the Filament Cost Calculator attempts to account for multiple printers, and will divide the resulting TIME calculation by the amount of printers (NP) set.

The Development (DP) and Assembly (AP) costs are also included in the final calculation. With the modifications, the resulting calculation looks like this:

    WEIGHT = (PPKG/1000) * PW
    TIME = (PTP || OTP) * TTP
    [if printers to be accounted for] TIME = TIME / NP
    DEV = DP * PTP
    ASM = AP * PTP
    TOTAL = WEIGHT + TIME + DEV + ASM


The program then looks for the closest factor of 5 (CF5) that is higher than TOTAL, and performs another calculation for the BREAKEVEN point.


    BREAKEVEN = TOTAL * (CF5 - TOTAL)

Please note that the provided data is simply a suggestion, and users should set their own prices if and where applicable.

### Settings
The Settings Window allows custom numbers to be set for the following variables:

* Price per Kilogram
* Premium Hourly Price
* Offtime Hourly Price
* Number of Printers

The main window will refresh with the updated information after saving.