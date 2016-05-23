Grainsim is a simple Windows application for planning and simulation of brewing in Grainfather

# Main Features
* Calculation of water volume for mashing
* Calculation of the volume of sprage water
* Estimation of bitterness, the program uses a standard algorithm. This is very inexact. The correct formula would need large amounts of data, both on process and other ingredients.
* Simple and primive support for imports of recepies exported from Beersmith2
* Save, open and print recipes
* Adding new malt and hops

# Usage
To do the calculations, the application must know:

* Grainbill and and hops additions. Grainbill is provided in percent [%], not pounds or kilo grams. Hop additions are provided in grams/L, not just grams.
This is to facilitate easy change of gravity and volumes. Personally I also find it easier to interpret a recipe using percent instead of absolute weight.
* OG – The total starting gravity, including all fermentables, from cold steeping, mash and also those added in the fermentor. This is also the value used in combination with FG,  the gravity of the finished beer, to calculate the alcohol content.
OG  should not be confused with the gravity after boiling or after mashing. The program allows simulation of fermentables added to the fermentor, e.g. after fermentation have started. This means that if you add fermentables to the fermentor you will never be able to measure OG. The application will however provide both pre-boil gravity and post-boil gravity to make sure you are on track.
* Total volume in the fermentor, e.g. volume out from the counter flow chiller.Some brewers might prefer the volume in the keg or bottle. The problem with such approach is that the process differs between brewers, even for brewers with Grainfather and even between between brews by the same brewer. You just have to take the fermentor loss into account when planning the final volume. The advantage is that the volume after counter flow chiller is very deterministic and will hence increase the overall determinism in your brewing process.

# Settings

### Mash efficiency. 

Due to brewing process differences, like grain crush for example,  the mash efficiency will differ. This parameter is needed to be able to hit the expected gravity.

There are two ways to set this value. First and most straight forward is just brew a recipe designed in Grainsim. After mash take a reading of the volume (pre-boil volume) and gravity (pre-boil gravity). Note these values down and provide them to Grainsim. Use Mash efficiency under Settings meny. 

Second option is to calculate the mash efficiency your self and add the mash efficiency value. Use the same dialog as for the first option, but select "Mash efficiency" instead.

Default mash efficiency is 80%.