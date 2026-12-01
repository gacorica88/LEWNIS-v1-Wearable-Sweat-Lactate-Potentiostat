# Ethical and societal considerations

[← Back to README](../README.md)

From the LEWNIS v1 design report.

## Public health
LEWNIS tracks lactate, a marker that rises in serious conditions like sepsis and shock, so continuous readings could alert care teams sooner than occasional blood tests. Because it reads sweat instead of blood, patients avoid repeated needle sticks, along with the discomfort and infection risk that come with them. The main public-health risk is false confidence: the relationship between sweat lactate and blood lactate is still not fully understood and is affected by things like the environment and the delay before sweating starts. LEWNIS should therefore be presented as a trend-monitoring tool used alongside standard blood tests, not a replacement, until clinical studies confirm its accuracy.

## Public safety
LEWNIS sits directly on a patient's skin, so electrical safety comes first: it runs from a 3.3 V supply, and the ~91 kΩ feedback resistance in the sensing amplifier keeps sensor currents in the microamp range. The device should only take measurements on battery power, never while a patient is connected and the USB-C port is plugged into a wall charger. The rechargeable lithium battery is managed by a dedicated charger chip (MCP73831) that controls charge current and voltage, but the board and battery still need a closed, rounded enclosure that protects the skin from heat, sharp edges and the exposed screw terminals. Before any clinical use, the design would need testing against IEC 60601-1, the international safety standard for medical electrical equipment, and the electrode strips should be single-use to prevent cross-contamination between patients.

## Public welfare
Hospital costs are often passed on to patients, and we do not want LEWNIS to add to the medical debt that many families already carry. Keeping the device low-cost and reusable helps keep lactate monitoring affordable. Needle-free monitoring also improves comfort, especially for children, older patients and people who fear needles. Because the ESP32-C3 sends readings wirelessly, patient data must be encrypted and handled under privacy laws such as HIPAA so that health information cannot be intercepted or misused.

## Global factors
LEWNIS depends on a global supply chain: its parts come from manufacturers based in the United States, Europe, Japan, South Korea, Taiwan and China, and the board is fabricated and assembled by JLCPCB in China. Tariffs or shipping disruptions could raise its cost or delay production, so using common, widely stocked parts reduces that risk. To be used outside the US, LEWNIS would need approval in each market (for example, FDA authorization in the US and CE marking under the EU Medical Device Regulation), and its Wi-Fi/Bluetooth module must meet each country's radio rules. It must also work in both hot, humid climates and cold, dry ones, since environmental conditions affect sweating and the sweat-blood lactate relationship. USB-C charging helps worldwide, because compatible chargers are available almost everywhere.

## Cultural factors
Because LEWNIS is worn on the skin, where it is placed should respect patients' modesty and religious or cultural norms; it should work on an easy-to-reach site such as the forearm so patients do not need to undress. Attitudes toward continuous monitoring and health-data collection differ between cultures and communities, so patients should be told clearly what is measured and where the data goes, and be able to decline. Instructions and any companion app should be available in multiple languages, and the board's status LEDs should use simple, universal signals instead of text.

## Social factors
LEWNIS is intended for all kinds of hospitals, not just well-funded ones. Most sweat lactate wearables so far have been built for athletes and sports training, but LEWNIS is meant for everyday patient care. Its simple battery/USB-C power and low-cost parts mean small rural and community hospitals can use it without special lab equipment. Because it measures lactate electrochemically rather than by shining light through the skin, it avoids the skin-tone bias found in pulse oximeters, but it should still be tested on patients of different ages, skin types and sweat rates to confirm it works equally well for everyone. It could also ease nurses' workload by reducing repeated blood draws.

## Environmental factors
LEWNIS separates the reusable electronics from the sensor: the electrode strip connects through screw terminals, so only the small strip is thrown away while the board is reused for many patients. It runs on a rechargeable battery charged over USB-C instead of disposable batteries, which cuts battery waste. The board is kept small (60 × 40 mm, two layers) to limit material use, and it should be ordered with lead-free (RoHS-compliant) assembly. At end of life, the board and battery should be recycled as electronic waste, and used electrode strips, which have touched sweat, disposed of as medical waste.

## Economic factors
Economists are warning of rising recession risk in late 2026, with slowing job growth and higher energy prices, even though headline growth numbers still look strong; in a downturn, hospitals and patients both have less to spend. LEWNIS keeps its cost low by using common, mass-produced parts (an ESP32-C3 module, Microchip op-amps, a TI ADC) on a simple two-layer board that a low-cost service like JLCPCB can build and assemble. Because the electronics are reusable, the main recurring cost is the electrode strip. Replacing some blood draws with sweat readings could also save hospitals money on needles, lab tests and nursing time, which matters most when budgets are tight.

## Sources
- Yang, Hong & Park (2024), "Wearable device for continuous sweat lactate monitoring in sports: a narrative review," *Frontiers in Physiology*: https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2024.1376801/full
- KTH Royal Institute of Technology news release on sweat lactate sensors: https://www.eurekalert.org/news-releases/932972
- Economic Policy Institute, "The next recession" (Nov 2026): https://www.epi.org/?p=328016
- investingLive, Oxford Economics US business-cycle indicator: https://investinglive.com/news/recession-signal-flashes-on-oxford-economics-us-indicator-but-spending-shows-no-sign-of-cracking/
