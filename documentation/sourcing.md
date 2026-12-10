# Sourcing

Each version of Maggy uses additional components that must be purchased separately from the PCB files.

| Part                                         | Quantity    | Notes                                                           |
| -------------------------------------------- | ----------- | --------------------------------------------------------------- |
| [Teensy 4.1](#teensy-41)                     | 1           | Order with pre-soldered pin headers                             |
| [Solenoids](#solenoids)                      | 4           | 19 × 12 mm, about 480 turns                                     |
| [Base magnets](#base-magnets)                | 8           | Ø20 × 4 mm neodymium ring magnets with a countersunk M3 hole    |
| [Levitating magnet](#levitating-magnet)      | 1           | Ø50 × 4–5 mm neodymium disk magnet                              |
| [Power supply](#power-supply)                | 1           | USB-C Power Delivery, must support **12 V**                     |
| [Screws and spacers](#screws-and-spacers)    |             | M3, ideally non-magnetic                                        |
| [Protective plates](#protective-plates)      |             | Laser cut 3 mm acrylic                                          |

> [!WARNING]
> The magnets are strong enough to pinch fingers and break if they snap together. Keep them away from each other, from pacemakers and from magnetic storage media.

## Teensy 4.1

The board is controlled by a [Teensy 4.1](https://www.pjrc.com/store/teensy41.html). If you want to avoid a lot of soldering, ensure that you order with the headers pre-soldered.

Example options:
- [Digi-Key](https://www.digikey.no/no/products/detail/sparkfun-electronics/20360/16688096)
- [Elfa Distrelec](https://www.elfadistrelec.no/no/teensy-utviklingskort-med-headers-sparkfun-electronics-dev-16996/p/30216161)
- [RS Online](https://no.rs-online.com/web/p/microcontroller-development-tools/2836911)

The Teensy is programmed through its own micro-USB port, so you also need a micro-USB cable that carries data, not only power. The USB-C port on the board only supplies power.

## Solenoids

The solenoids are standard 19 × 12 mm copper coils sold for maglev kits, with about 480 turns and a resistance of about 4 Ω. Searching for "19x12 maglev electromagnet" should give many options.

Example options:
- [AliExpress](https://www.aliexpress.com/item/4000076659177.html)
- [Amazon (US)](https://www.amazon.com/Magnetic-Levitation-Electromagnetic-Induction-Experiment/dp/B0B92X4MB2)
- [Amazon (DE)](https://www.amazon.de/-/en/Magnetic-Floating-Electromagnetic-Induction-Experiment/dp/B0B8Z66W5S)

## Base magnets

Maggy uses axially magnetised neodymium magnets with counterbore holes for an M3 screw attaching it to the PCB. The choice of magnet is flexible, but ensure that the dimensions are similar to the ones listed below. The stronger the magnet, the better (i.e., N40 > N35). Also, all magnets on a single unit should have the same polarity, so it’s advisable to purchase them from the same supplier.

Example options:
- [20 × 4 mm magnet with mounting hole (Supermagneter)](https://supermagneter.no/magnet-med-monteringshull-20x4mm-id794)
- [20.0 × 4.5 × 4.0 mm N42 ring magnet with countersunk hole, north pole (Magnet-Shop)](https://www.magnet-shop.com/neodymium/ringmagnets/ringmagnet-20.0x4.5x4.0-mm-n42-nickel-counterbore-n-pole)

## Levitating magnet

The levitating magnet is an axially magnetised neodymium disk of Ø50 mm and 4–5 mm thickness. The choice is flexible, but a thicker and heavier magnet has a higher moment of inertia, which makes it easier to stabilise. 

Example options:
- [50 × 5 mm disk magnet (Supermagneter)](https://supermagneter.no/diskmagnet-50x5mm-id752)
- [50.0 × 4.0 mm N40 disk magnet (Magnet-Shop)](https://www.magnet-shop.com/neodymium/discmagnets/discmagnet-50.0-x-4.0-mm-n40-gold-holds-21-kg)

## Power supply

The board is powered through its USB-C port by a USB Power Delivery (PD) capable of supplying **12 V**. The PD controller on the board requests 12 V, and if the charger cannot supply it, the board gets a lower voltage and levitation may not work. 

An example option is the [Raspberry Pi 27 W USB-C power supply](https://www.raspberrypi.com/products/27w-power-supply/), which supplies 12 V at up to 2.25 A. Most laptop chargers also support 12 V, but check the voltages printed on the charger before using it.

## Screws and spacers

Screws, spacers and nuts are all standard M3 and should be available everywhere. If possible, use non-magnetic screws. Maggy has previously used these spacers for space between PCB and covers/box:

- [M3 spacer, 15 mm, male–female (Würth 971150354)](https://www.digikey.no/no/products/detail/w%C3%BCrth-elektronik/971150354/9488642)
- [M3 spacer, 15 mm, female–female (Würth 970150354)](https://www.digikey.no/no/products/detail/w%C3%BCrth-elektronik/970150354/9488567)

## Protective plates

The board can be protected by laser cut plates of 3 mm acrylic, held by spacers in the four corner holes. Use the cutting file in [protective-plates/protective_plate.svg](../protective-plates/protective_plate.svg). It was made for v4.1, which has the same outline and corner holes as v4.4. Cutting files for earlier boards are attached to the releases of v2.6, v4.0 and v4.1.

## Other

Also consider that you might need USB cables for connecting to a computer, some antistatic insulation and cardboard boxes for storage.
