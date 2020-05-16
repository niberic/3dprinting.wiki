# Overview

The stock Ender 3 Pro is moderately loud, and it's not easy to sleep in the same room with it. I modded my E3Pro in order to make it much more bearable to be in the same room with. Its current state is a nice white noise generator, even at night.

**Disclaimer**, this is purely how I went about doing this and I wanted to share with the community some of my notes that I took along the way. There are plenty of different ways of making your printer quieter and I hope this will help nudge someone into the right direction with some of the ideas I came up with.

I tackled this in the following order:

1. [Mainboard](#mainboard)
2. [Hotend Fan](#hotend-fan)
3. [Parts Cooling Fan](#parts-cooling-fan)
4. [Electronics box Fan](#electronics-box-mainboard-fan)
5. [PSU Fan](#psu-cooling-fan)
6. [Vibration dampening feet](#vibration-dampening-feet)

IMO, A rough order in terms of impact of each change:

Mainboard >>> Hotend fan = Electronics fan > Parts Cooling = PSU > Vibration Feet

My overall costs are as follows:

1. EZBoard Lite v1.1 - $99
2. Sunon 4020 Fan - $7.30
3. Sanyo-Denki 5215 Blower - $10.99
4. Orion 4010 25dBA Fan - $10.78
5. Noctua 92mm Redux Fan - $10.95
6. A pack of 2-dot squash balls - $26 for 8 squash balls. $10 for 2 balls.

Room for improvement:

* Replace my electronics box fan. Either with a 4010 Orion 20dBA, OR print a new electronics enclosure that can fit a larger fan + buck converter.

---
## Mainboard

The stock printer makes lots of robot-y noises when the bed and hotend moves around. The reason for this is due to the stock stepper motor drivers. A new mainboard with better drivers is an easy solution to make the printer movements much quieter. 

[EZBoard](https://i.imgur.com/F0dhplf.jpg)

I opted for the [TH3D EZBoard Lite](https://www.th3dstudio.com/product/ezboard-lite/).

1. Drop-in replacement for the Ender 3 (and other printers).
2. TMC 2208 stepper drivers (with support for both Stealthchop and Spreadcycle stepper modes)
3. 32-bit CPU
4. Filament sensor header (for TH3D EZOUT)
5. Built-in support for TH3D products like the EZABL, EZOUT, etc.
6. Easy firmware updates via their online firmware compiling application.

A popular alternative is the SKR Mini E3, which comes with TMC 2209 drivers, and is a fraction of the price (~$35-$40).

Having the X and Y axis in Stealthchop nearly eliminates all movement noises from the printer! At this point, the fans are the noisiest part of the printer. I tackled those next.

---
## Cooling

The fans for Ender 3 (and Pro) all run 24V fans, which are a different voltage compared computer case fans (12V). The one exception is the fan inside the Ender 3 Pro's Meanwell LRS-350-24 PSU. This fan is _usually_ 12V instead of 24V, and I tested my fan header inside my PSU to confirm. The label of my PSU fan also specified that it was a 12V fan.

The stock fans are the following:

1. Hotend - 1x 40x40x10 24V fan 
2. Parts Cooling - 1x 40x40x10 24 blower fan
3. Electronics Box - 1x 40x40x10 24V fan
4. Meanwell LRS-350-24 PSU Fan - 1x 60x60x15 12V fan

### Currently used fans:

|  Part | Item | Price Paid | Item Notes | Picture | User Notes |
| --- | --- | --- | --- | --- | --- |
|  Fan - Hotend | [4020 Sunon 21 dBA 24V fan](https://www.mouser.com/ProductDetail/369-MF40202V21UA99 "4020 Sunon 21 dBA 24V fan") | $7.30 | MFR#: MF40202V2-1000U-A99 | https://imgur.com/h5krssT | Pretty quiet, lots of air flow. Requires 4020 compatible hotend shroud. |
|  Fan - Parts Cooling | [5215 Sanyo Denki 24V fan](https://www.mouser.com/ProductDetail/109BC24GC7-1 "5215 Sanyo Denki 24V fan") | $10.99 | MFR#: 109BC24GC7-1 | https://imgur.com/ib3kUG7 | Lots of air flow. Fits 5015 hotend shrouds without a problem. |
|  Fan - Electronics Box | [4010 Orion 25 dBA 24V fan](https://www.mouser.com/ProductDetail/670-OD401024HB "4010 Orion 25 dBA 24V fan") | $10.78 | MFR#: OD4010-24HB |  | Moderately loud, definitely loudest part of my printer. The 20 dBA fan would be a better alternative. |
|  Fan - PSU | [92mm Noctua NF-B9 Redux 1600 RPM Fan 3-Pin](https://smile.amazon.com/gp/product/B00KF7OMTI/ "92mm Noctua NF-B9 Redux 1600 RPM Fan 3-Pin") | $10.95 |  | https://i.imgur.com/PrmmrKM.jpg | Super quiet. Replaced stock 12V PSU fan |

From my research, the stock fans are pretty junk, and tend to fail over the course of a few months. I opted to replace them all after about a month. I also couldn't find any specifications on the fans.

### List of different fans and their specifications:

|  Manufacturer | Model | Size (HxDxW) | Bearing | Voltage | RPM | dBA | Airflow (CFM) | Airflow (m^3/h) | Static Pressure (H2O - inches) | Static Pressue (H2O - mm) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  Sunon | [MF40202V2-1000U-A99](https://www.mouser.com/ProductDetail/369-MF40202V21UA99 "MF40202V2-1000U-A99") | 40x20x40mm | Vapo | 24 | 6000 | 21 | 7.7 | 13.0823 | 0.17 | 4.318 |
|  Orion | [OD4010-24HB](https://www.mouser.com/ProductDetail/670-OD401024HB "OD4010-24HB") | 40x10x40mm | Dual Ball | 24 | 6000 | 25 | 7 | 11.893 | 0.1 | 2.54 |
|  Orion | [OD4010-24MB](https://www.mouser.com/ProductDetail/OD4010-24MB "OD4010-24MB") | 40x10x40mm | Dual Ball | 24 | 4800 | 20 | 6 | 10.194 | 0.08 | 2.032 |
|  Noctua | [NF-A4-x10 PWM](https://noctua.at/en/products/fan/nf-a4x20-flx "NF-A4-x10 PWM") | 40x10x40mm | SSO2 | 12 | 5000 | 19.6 | 5.24 | 8.9 | 0.077 | 1.95 |
|  Noctua | [NF-A4x20 FLX](https://noctua.at/en/products/fan/nf-a4x10-pwm "NF-A4x20 FLX") | 40x20x40mm | SSO2 | 12 | 5000 | 14.9 | 5.53 | 9.4 | 0.089 | 2.26 |
|  Sanyo Denki | [109BC24GC7-1](https://www.mouser.com/ProductDetail/109BC24GC7-1 "109BC24GC7-1") | 52x52x15mm | Ball | 24 | 6200 | 43 | 4.4 | 7.4756 | 0.86 | 21.844 |

### Hotend Fan

[Sunon 4020](https://i.imgur.com/h5krssT.jpg)

**Recommend**: 4020 Sunon 21dBA 24V

**Drop-in Replacement**: 4010 Orion 20dBA 24V

**Quietest Recommend**: 4020 Noctua 14.9dBA 12V + Buck Converter

The Sunon is by no means "silent", but it's the most powerful of the bunch that still remains really quiet for the performance. 

For what it's worth, here is a sound recording from 1ft away from my printer using a Samsung Galaxy S8's microphone pointing directly at the printer: 

https://drive.google.com/file/d/1d3HIeb1muERpQUtYpTbak1tWyx20GWpi/view?usp=sharing

Noctua or no Noctua is hotly debated here, so it's up to you to make a decision! I listed the specs up above so you can make a more informed choice. In my opinion, I recommend not going with Noctuas for the hotend. They don't come in 24v variations, so they require a buck converter to get one to work. I personally didn't want to install a buck converter, and I wanted to keep the wiring simple. They also have slightly lower static pressure (but not by much!). 

If bottom-line quietness is desired, then I would recommend the 4020 Noctua at a bare minimum and not the 4010 Noctua. It's quieter and performs better at the cost of being twice as thick.

My main concern of using the 4010 Noctua is the potential for heat creep due to lack of cooling. This can potentially cause clogs during longer prints, that can be difficult to troubleshoot. YMMV as there are people who use a 4010 Noctua successfully without any problems. 

If I could find the specs for the stock Ender 3 Fans, then I would love to compare those to the 4010 Noctua to see how the Noctua stacks up! I really couldn't find any information besides that they're 4010 generic fans, so I cannot comfortably recommend a 4010 Noctua as a replacement. Again, highly YMMV here, and you're welcome to disregard short blurb here. =D

### Parts Cooling Fan

[5215 Blower](https://i.imgur.com/ib3kUG7.jpg)

I have a [52x15 blower fan](https://www.mouser.com/ProductDetail/109BC24GC7-1) for my parts cooling. You can also get a 50x15 blower as they are also very common. This also requires you to print a new hotend cooling shroud like a petsfang, smoothfang, herome, etc.

I usually run mines anywhere between 0-60% depending on the filament I'm printing. It's quiet enough and my overhangs are decent. 

Alternative solutions are to use hotend shrouds that utilize 4020 fans instead of blowers, but YMMV. 

More fan recording sounds from 1ft away with the hotend fan on and the 5215 blower at different fan speeds using a Samsung Galaxy S8's microphone:

1. [0 fan speed. Only hotend (4020 Sunon)](https://drive.google.com/open?id=1d3HIeb1muERpQUtYpTbak1tWyx20GWpi)
2. [30 fan speed](https://drive.google.com/open?id=1036cyRqDsdLjnCp9G_bqjv93xILRpk3i)
3. [50 fan speed](https://drive.google.com/open?id=1l1QESph_UFTFkWvpY8BZ1hh11Bs_avHp)
4. [70 fan speed](https://drive.google.com/open?id=1YQhcVUe9VSsXVZVG4k0YyZqsblS94RWY)
5. [90 fan speed](https://drive.google.com/open?id=1ED9KCk14_GMMn5PgycRg9jUIBHcOw9SO)
6. [100 fan speed](https://drive.google.com/open?id=1vBvuwiJWuKm_iWYZFlFCXlR2qP0XgNNE)

### Electronics Box (Mainboard) Fan

**Recommend**: 4010 Orion 20dBA 24V Fan

I originally bought [this 24v 25dBA 4010 Orion fan](https://www.mouser.com/ProductDetail/670-OD401024HB), but I should have ordered the [20 dBA variation](https://www.mouser.com/ProductDetail/OD4010-24MB). The 25dBA fan is fairly audible, but not unbearable. 20-21 is a good sweet spot. 

The issue with the 25dBA Orion is that it makes a fairly loud and audible "whiny" sound. Likely due to the close proximity of the countertop, it's pretty annoying! I installed a PVC mesh fan filter between the fan and the electronics box cover and that definitely helps drown out some of the noise, but not all of it.

Currently this is the loudest fan on my printer, and it'll be replaced eventually when I get around to it.

### PSU Cooling Fan

[92MM Psu Mod](https://i.imgur.com/PrmmrKM.jpg)

People report of either 60x15mm 12v or 24v fan inside the PSU. My Meanwell PSU had a 12v fan inside. I replaced it with an [92mm 12v Noctua Redux fan](https://smile.amazon.com/gp/product/B00KF7OMTI/) inside [this printed enclosure](https://www.thingiverse.com/make:709172). I haven't come across any problems with my PSU fan, and it's been super quiet. 

More details of the PSU mod at my Thingiverse make: https://www.thingiverse.com/make:709172

**IMPORTANT** Messing around inside a PSU is incredibly dangerous and you should be *very* careful with replacing the PSU fan. **Do not** drop anything metallic inside, or accidentally bridge a connection using a screw driver. You can very easily hurt yourself or damage the PSU if you're not careful. Realistically, it only involves you removing the stock fan and plugging in a new one, but it's still important to be very careful!

---
## Vibration dampening feet

[Vibration Feet](https://i.imgur.com/WoQYXnB.jpg)

Design: https://www.thingiverse.com/thing:3895933

I modified aeropic's half squash ball design to fit in the 2040 extrusion of the Ender. This does a phenomenal job dampening all the printer vibrations from transferring to the countertop that my printer is sitting on. I didn't notice any detrimental effects on print quality from this mod, and because the feet are screwed into the extrusion using t-nuts, it's super secure!

The squash balls are moderately expensive, but do a great job as vibration dampeners! There are other designs that use entire squash balls and lift the printer higher, but I like the using these as they're more low-profile.

---
## How to install new fans

This is up to you and what you're comfortable with. All the fans I bought came with bare leads (besides the Noctua redux fan), so it required me to do some sort of crimp or soldering job. The below is what I did, and includes a little bit of research I did into alternative solutions. There are plenty of different ways to go about this!

### Crimping route

A way to go about crimping is to crimp 2.54 JST-XH connectors using a crimping tool like the Engineers PA-09. To make my hotend and parts cooling fans hot-swappable, I crimped them with 2.5mm JST-SM connectors, which lock into eachother securely. An alternative to JST connectors would be to use DuPont connectors. I used the following kits/tools to do this:

|  Part | Item | Price Paid | User Notes |
| --- | --- | --- | --- |
|  Wiring Connectors | [2.54mm JST-XH Connectors Hilitchi 2/3/4/5 Pin JST-XH connector kit](https://smile.amazon.com/gp/product/B015Y6JOUG/ "2.54mm JST-XH Connectors Hilitchi 2/3/4/5 Pin JST-XH connector kit") | $10.69 | Mainboard/fan connectors |
|  Wiring Connectors | [2.5mm JST-SM Connectors:](https://smile.amazon.com/gp/product/B0188IN930/ "2.5mm JST-SM Connectors:") | $7.99 | Used for hotend fans to make them hot swappable. Can also use DuPont connectors. |
|  Wiring Tools | [Engineers PA-09 for AWG32-20 Wires](https://smile.amazon.com/gp/product/B07QM9X536/ "Engineers PA-09 for AWG32-20 Wires") | $45.90 | Can be replaced with cheaper alternatives. |

### Soldering route

A more permanent solution is to splice and solder the old fan cable wires to the new ones. This is a pretty straightforward soldering job if you're comfy with small gauge wires.

### Soldering alternative - Butt connectors

An alternative solution is to use various different butt connectors like the ones below. They look pretty easy to do, with one requiring a heat gun, while the other requires a pair of pliers. Note these are only examples of the type of connectors you can use. More research should be done!

[Heat shrink butt connectors](https://smile.amazon.com/Sopoby-Connectors-Electrical-Waterproof-Automotive/dp/B01DPS8DPM/)

[UY-IDC Butt connectors](https://smile.amazon.com/UY-3M-Scotchlok-Butt-Connector-Pack/dp/B01K3HZ2IO/)

# Closing thoughts

Hope this helps someone! Pardon any formatting errors. 