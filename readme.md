<h1 align="center"><br><img src="images/klipbake.png" width="50%"></a><br>KlipBake - a klipperized oven project<br></h1>

This project involves a modified toaster oven, controlled with Kalico firmware, to handle filament drying, annealing, reflowing, and filament temperature testing. Built mostly with spare parts, it’s a fun project using affordable, safe components. The oven can dry up to 3kg filament spools and supports tests like [HDT testing](https://github.com/TheAdeo/HDT-testing) for comparing temperature handling across different filaments.

> [!WARNING] 
> This project involves potential hazards, so a basic understanding of mains wiring and general electronic safety is essential. If you fuck around you will find out.

## About the ICQN oven

The ovens inner dimensions are 27.5 cm deep (y), 30 cm wide (x), and 15 cm in height (z) between the bottom and top heating elements. The top heating element is 13 cm above the grate, but it's recommended to keep a 2 cm distance from it.

## Printed box vs. integrating electronics into the cold part of the oven

Initially, we planned to integrate all the electronics into the "cold part" of the oven, but we quickly realized that fitting all the components neatly would be difficult. Additionally, the "cold part" wasn't as cold as expected—temperatures were measured above 90°C when the oven was set to 150°C.

That's when the idea of a separate box with an umbilical came up, which turned out to be a great solution.

## Rewiring the oven

The first step is to remove all of the stock electronics from the oven, making sure to take note of how everything was originally wired. Once that's done, you’ll add your own cables and thermistors, routing them through the umbilical to the printed box.

Initially, I started with only two thermistors but quickly added more. Additional thermistors can be installed by drilling a small hole in the oven frame and securing them with RTV.

The oven has two heating elements, which can be controlled separately, but I found it easier to wire them together as a single unit. The heating elements are controlled via the SSR.

The light and fan are controlled via the 2-port relay.

## Bill Of Materials (BOM) 

| Description | # | Link | Comment |
| --- | :-: | --- | --- |
| ICQN oven | 1 | [Amazon](https://www.amazon.se/gp/product/B09XQN816T/) | 20 liter |
| Raspberry Pi 3b+ | 1 | [Digikey](https://www.digikey.se/en/products/detail/raspberry-pi/SC0073/8571724) | Any version should be fine |
| SD-card | 1 | [Amazon](https://www.amazon.se/dp/B0B7NXBM6P) | Any version should be fine |
| SKR Pico | 1 | [Amazon](https://www.amazon.se/dp/B09VL3MM5V) | |
| 2 Channel Relay 5v PCB | 1 | [Amazon](https://www.amazon.se/dp/B0BQ78PHMR) | |
| Omron G3NA-220B 20A SSR | 2 | [Digikey](https://www.digikey.se/short/98tv08f3) | |
| MeanWell HDR-30-24 | 1 | [Amazon](https://www.amazon.se/dp/B06XWVHW8V) | |
| Buck converter | 1 |  | |
| Mini12864 Display | 1 | [Amazon](https://www.amazon.se/BIGTREETECH-Mini12864-intelligent-bakgrundsbelysning-3D-skrivare/dp/B08N693VQN) | |
| STM32 mini12864 module | 1 | [Aliexpress](https://www.aliexpress.com/item/1005002746773091.html) | Module for USB |
| 4010 Axial Fans | 1 |  | 24v |
| 6020 Axial Fans | 1 |  | 24v |
| Filtered AC inlet | 1 | [Digikey](https://www.digikey.se/sv/products/detail/te-connectivity-corcom-filters/3-1609115-3/2032291) | |
| AC Power switch | 1 | [Amazon](https://www.amazon.se/dp/B073PCDBP1) | |
| M3 Heatset inserts | 60+ | [Aliexpress](https://www.aliexpress.com/item/4000232858343.html) | M3x5mmx4mm |
| Flat ribbon cable | 1 | [Amazon](https://www.amazon.se/dp/B07DKB4M1H) | Comes in different sizes |
| Spade connectors | ? | [Digikey](https://www.digikey.se/en/products/detail/te-connectivity-amp-connectors/2-520184-2/289250) | |
| Fork Spade Terminal | ? | [Digikey](https://www.digikey.se/en/products/detail/molex/0191980006/279166) | |
| Conduit cable | 1 | [Amazon](https://www.amazon.se/dp/B00VIGNIGI) | ID 19mm |
| RTV | 1 | [Amazon](https://www.amazon.se/-/en/Generic-Silicone-Sealant-Temperature-Adhesive/dp/B09V522M9X) | HT for min 250c |
| NTC 3950 Thermistor | Yes | [Amazon](https://www.amazon.se/dp/B07Z3D51B8) | |
| M3 Nut | 4 | [Aliexpress](https://www.aliexpress.com/item/32553430918.html) | |
| M5 Nut | 4 | [Aliexpress](https://www.aliexpress.com/item/32553430918.html) | |
| DIN-rail | 2 | [Aliexpress](https://www.aliexpress.com/item/4001002262174.html) | Cut to 190mm |
| Rubber Compressor Foot | 4 | [Aliexpress](https://www.aliexpress.com/item/32990144547.html) | |
| Emergency endstop button | 1 | [Amazon](https://www.amazon.se/dp/B088CT435T) | |
| 3-pack of mushroom buttons | 1 | [Amazon](https://www.amazon.se/dp/B09F2WFV3Z) | 22mm |
| Wires | Yes |  | You'll need a variety of sizes |


## Printed parts

Printable on a 250x250 printer. The biggest part is 250x210mm.

Recommended print settings: 
```
Layer height: 0.2mm
Extrusion width: 0.4mm, forced.
Infill percentage: 40%
Infill type: grid, gyroid, honeycomb, triangle, or cubic.
Wall count: 4
Solid top/bottom layers: 5
```

## Sources/ acknowledgements

Huge thanks to Panzarkatten for kickstarting this project! Through multiple streams, we collaborated to piece together all the parts, components, and overall design. Check out his work here: https://github.com/panzarkatten/

## Sources/ acknowledgements

* https://hackaday.io/project/171619-not-just-a-reflowDisplay instructions and inspiration
* https://github.com/mjonuschat/NightOwl for inspiration on the e-box design
* https://github.com/TheAdeo/HDT-testing for easy scientific method and inspiration with his own oven
* https://github.com/cmdremily/BoronTrident/blob/master/electronics/donts.md
* https://docs.vorondesign.com/build/electrical/ for safety information