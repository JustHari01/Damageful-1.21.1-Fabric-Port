# Damageful (Unofficial) for Fabric 1.21.1

Floating labels show health changes on nearby living entities. Press H to configure distance, lifetime, colors, scale, motion, self damage and percentage display. Healing uses a plus sign. Damage uses a color gradient.

Install on the client with Java 21, Fabric Loader 0.16.14, Fabric API 0.116.19 and owo-lib 0.12.15.4+1.21. Do not install a second damageful JAR.

Use Gradle 8.14.3 and Java 21 to run `gradle clean build`. The output is in build/libs.

This fork fixes healing percentages, uses consistent decimal formatting, corrects RGB defaults and opens settings once per key press. Headless checks cover class loading and number formatting. In-game visuals, controls and compatibility with other rendering mods remain untested.

Based on [Damageful by Zaksen_](https://github.com/ZaksenCode/Damageful/tree/64f91f9452d3393fbf086a475657ba95618b1e4e), MIT. Independent port by JustHari01.

This unofficial port was developed with AI assistance.
