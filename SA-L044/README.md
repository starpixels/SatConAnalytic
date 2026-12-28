# A million satellites over your backyard

**[Download the simulation](https://github.com/starpixels/SatConAnalytic/raw/refs/heads/sa-l044/SA-L044/StarPixels-Million-Satellites.zip)** · StarPixels Astro · SA-L044

Unzip the file and open `StarPixels-Million-Satellites.html` in a browser with JavaScript enabled. It runs offline. The [HTML file](StarPixels-Million-Satellites.html) contains the source code and star chart data.

Enter a U.S. ZIP code, then select **Show my sky**. Try **Suburbs** and **Dark sky**. The map uses the approximate ZIP location about 97 minutes after local sunset. It runs entirely on your device. The telescope tab always shows the original Denton experiment.

## Reproduce the episode

Select **Reset to episode** for the exact Denton position.

1. Start with **Trial 1**, **Suburbs** and **Medium**. The sky over Denton has 17,477 sunlit satellites more than 10° above the horizon. How many are bright enough to see? Zero.
2. Switch to **Dark sky**. Every satellite stays put. Now 606 are bright enough to see.
3. Change the satellite brightness. The count drops to zero on **Fainter** and climbs to 4,652 on **Brighter**.
4. Select **Denton telescope** to see what crossed a small square around the middle star in Orion’s Belt over five minutes. Try another trial or save the results as a CSV.

## What the numbers mean

The reference sky represents Denton, Texas at 7:57 p.m. Central on February 23, 2027. For other locations the simulation calculates sunset, adjusts the positions of the Earth, Sun and satellites, and redraws the sky. Local lighting and weather can differ. Under the same settings as the episode, Trial 1 at Medium under a Dark sky gives 427 in Santa Barbara, California (93101). I divided one million satellites among six groups of circular orbits. Each trial changes their starting positions. The brightness settings are assumptions. Actual designs and reflections could change what you see.

The telescope view uses the recorded totals from 24 five-minute runs. The first had 632 sunlit paths in the square. The average was about 656. A passing satellite can be too faint to leave a visible streak.

## Sources and credits

- Rick Wood · StarPixels Astro. The Denton experiment adapted [Olivier Hainaut’s SatConAnalytic](https://github.com/ohainaut/SatConAnalytic/tree/2074b1944a82410f11558c3c8f02ebc905acc61d). This browser version independently calculates the sky view using the same model. The upstream project’s [license](../LICENSE) is included in the repository.
- [FCC DA 26-1273, page 2](https://docs.fcc.gov/public/attachments/DA-26-1273A1.pdf) provides the orbital ranges.
- Star positions come from [D3-Celestial](https://github.com/ofrohn/d3-celestial/blob/master/data/stars.6.json) by Olaf Frohn, using XHIP by Anderson and Francis (2012). The HTML includes the catalog license.
- ZIP coordinates © [GeoNames](https://www.geonames.org/) via [zauberware](https://github.com/zauberware/postal-codes-json-xml-csv), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The offline file combines and compacts 41,194 U.S. and territory entries. A community point is approximate. Not every postal code has a match.
- The solar calculations follow the [standard sunset convention](https://gml.noaa.gov/grad/solcalc/calcdetails.html) and approximate solar coordinates from Jean Meeus, *Astronomical Algorithms*.
