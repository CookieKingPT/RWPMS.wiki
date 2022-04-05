# Z1B Documentation - By Nyxw

## Values you'll need:

* Loading time of the game
* How much memory you allocated
* Time it takes to load 16 chunks
* Record the Average, 1% and 0.1% lows during a PvP Game of your choice! I recommend MSI Afterburner 

## Calculations

* Calculation order: Delta > Alpha > Zeta

* Deltas:<br>

Chunk Calculations = 16(Set number of Chunks) / Delta C(Time taken to load the 16 chunks) <br>
Memory Calculation = Delta M(Memory allocated to the game) / 16

* Alphas:<br>

Framerate Calculations (Alpha F) = (Avg or 1% Low or 0.1% Low) * Chunk Calculation <br>
Chunk Grade (Alpha C) = If the **Chunk Calculation Result** is lower than 2, then it is a FAIL. If not, then it's a PASS. Score deduction of 115 if FAIL, 0 if PASS! <br>
Loading Grade (Alpha L) = If the **Delta L ( Time taken to load chunk )** is smaller than 25, it's a PASS, if not, a FAIL. If it FAILS there is a point deduction of 70, if it passed, no points are deducted!

* Zetas: <br>

FINAL SCORE (Before Cut) = The average of all **Alpha F**s + 240 (If you're curious, without this, some score can be set super low, causing the numbers to go into the negatives. This serves as a prevention.)
FINAL SCORE (After Cut) = Final Score (BC) - Alpha C - Alpha L - Memory Calc

## Report Issues / Give Suggestions
I may look into the GitHub issues section from time to time, but if it is urgent, please DM me on Discord: Exynios#6680

## Downloads

Folder for Beta Releases: [Go to Google Drive](https://drive.google.com/drive/folders/1jd4EmHUhR2HFnpjGNITb9K5JM908psbD?usp=sharing) <br>
Direct Z1B Download (After you click the link, go to the top left, click File, and find the Download option. Download as XLSX! ONLY USE IT IN THE EXCEL PC APP OR GOOGLE SHEETS. EXCEL WEB DOESN'T RECOGNIZE =IF, BREAKING THE SYSTEM): [Go to Google Drive](https://docs.google.com/spreadsheets/d/1FATxv4aDaG2_bfF0beWPmQEDdkOO0V_d/edit?usp=sharing&ouid=104818453944480533168&rtpof=true&sd=true)

# Z1PR Documentation - By Nyxw

## Changes

* Multipliers removed in exchange for a better system
* Added a Info Box with explanations about grades and test outcomes
* Balanced point deductions
* Alphas C and L are now called (name) tests instead of grades
* Added Chunk Difficulty Test (Alpha CD) (If chunk loading diff is bigger than 2, deduct 35 points) (The Difference is between Modded Chunk Loading and Vanilla Chunk Loading as per suggestion of [ChiefChippy2](https://hypixel.net/members/chiefchippy2.3029656/))
* Added Chunk Loading Diff (Delta CM - Delta CV)
* 3 grades added! Copper(Worst), Silver(Decent) and Gold(Noice)
* All columns now should have enough space to display the whole text.

## Report Issues / Give Suggestions
I may look into the GitHub issues section from time to time, but if it is urgent, please DM me on Discord: Exynios#6680

## Downloads

Folder for Pre-Releases: [Go to Google Drive](https://drive.google.com/drive/folders/1qtHhwNE6mE_K4Mwinl1p1XS8FDK-uRPw?usp=sharing) <br>
Direct Z1B Download (After you click the link, go to the top left, click File, and find the Download option. Download as XLSX! ONLY USE IT IN THE EXCEL PC APP OR GOOGLE SHEETS. EXCEL WEB DOESN'T RECOGNIZE =IF, BREAKING THE SYSTEM): [Go to Google Drive](https://docs.google.com/spreadsheets/d/16CTfmFVBljKSfOXKqN_96icw7I9CuymP/edit?usp=sharing&ouid=104818453944480533168&rtpof=true&sd=true)
