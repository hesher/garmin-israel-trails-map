# Israel trail map for Garmin watches

**[לקריאה בעברית](README.he.md)**

A free map of Israel for Garmin watches that support maps. Marked trails are drawn in their own colours, and the whole country is in one file.

**[Download the map](../../releases/latest/download/israel-trails-map.zip)** (54 MB)

## On the watch

Photos of the map on a Garmin Fenix.

<table>
<tr>
<td align="center" width="50%"><img src="images/watch-overview.png" width="300" alt="Zoomed out around Beit Oren, Mount Carmel. The wide purple line is the Israel National Trail."><br>Zoomed out around Beit Oren, Mount Carmel. The wide purple line is the Israel National Trail.</td>
<td align="center" width="50%"><img src="images/watch-haifa.png" width="300" alt="Haifa Wadis Trail, with water and toilet symbols"><br>Haifa Wadis Trail, with water and toilet symbols</td>
</tr>
<tr>
<td align="center" width="50%"><img src="images/watch-long-distance.png" width="300" alt="The Israel National Trail in purple, with a marked blue trail. The dashed lines are singletracks."><br>The Israel National Trail in purple, with a marked blue trail. The dashed lines are singletracks.</td>
<td align="center" width="50%"><img src="images/watch-singles.png" width="300" alt="Marked trails as solid lines, singletracks as dashed lines"><br>Marked trails as solid lines, singletracks as dashed lines</td>
</tr>
</table>

## What the map shows

| On the map | Meaning |
|---|---|
| <img src="images/line-trail.svg" width="120" alt="Red line"> | Marked hiking trail, in its trail colour |
| <img src="images/line-israel-trail.svg" width="120" alt="Magenta line with a black edge"> | Israel National Trail. Magenta on the map, looks purple on the watch. |
| <img src="images/line-long-distance-green.svg" width="120" alt="Wide green line with a black edge"> | Other long-distance route, in its trail colour |
| <img src="images/line-single.svg" width="120" alt="Dashed blue line"> | Mountain-bike singletrack, in its trail colour |
| <img src="images/line-single-no-colour.svg" width="120" alt="Dashed brown line"> | Singletrack with no recorded colour |

- Contour lines every 20 m
- Water, food, toilets, parking, viewpoints, shelters and bus stops
- Names in English where available, otherwise in Hebrew

## Install

1. Unzip the download.
2. Connect the watch to a computer by USB. A Mac needs an app such as OpenMTP.
3. Copy the `.img` file into the watch's `GARMIN` folder.
4. Disconnect, then turn the map on in the watch's map settings. Turn off other maps you installed yourself.

Tested on one Garmin Fenix. Other Garmin watches with maps should work, but have not been tested.

## Other versions

| File | Use it for |
|---|---|
| [israel-trails-map](../../releases/latest/download/israel-trails-map.zip) | **Most people.** Where trails overlap, shows the long-distance route. |
| [israel-trails-map-local](../../releases/latest/download/israel-trails-map-local.zip) | Where trails overlap, shows the local trail. |
| [israel-long-distance-layer](../../releases/latest/download/israel-long-distance-layer.zip) | Long-distance routes to turn on over the local map. |
| [israel-trails-see-through](../../releases/latest/download/israel-trails-see-through.zip) | Trails only, over the map already on your watch. |

## Safety

This is a hobby map made from volunteer data. It can be wrong or out of date. Do not rely on it alone, follow the signs on the ground, and check for closures and military areas (firing zones) with official sources before you go.

המפה מבוססת על נתוני מתנדבים ועלולה לכלול טעויות. אין להסתמך עליה בלבד. לפני היציאה יש לבדוק סגירות ושטחי אש במקורות רשמיים.

## Credits and licence

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), downloaded from Geofabrik on 14 December 2026. The map data is available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). If you share the map, keep this credit and licence.
- Elevation: SRTM and GMTED2010 terrain data courtesy of the U.S. Geological Survey; ETOPO1 terrain data from the U.S. National Oceanic and Atmospheric Administration; from the [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) dataset.
- Built with [mkgmap](https://www.mkgmap.org.uk/).

Not made or endorsed by Garmin. Found a mistake in a trail? Fix it on [OpenStreetMap](https://www.openstreetmap.org), or open an issue here.
