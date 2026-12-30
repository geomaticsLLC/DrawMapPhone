# DrawMapPhone

## Web addresses

| App | Address | Code |
|---|---|---|
| **DrawMapWeb**: Maine map, for a computer | https://geomaticsllc.github.io/DrawMapWeb/?data=maine | https://github.com/geomaticsLLC/DrawMapWeb |
| **DrawMapPhone** (this one): Maine map, for a phone or tablet | https://geomaticsllc.github.io/DrawMapPhone/?data=maine | https://github.com/geomaticsLLC/DrawMapPhone |
| **DrawMapWeb_Names**: US first names, for a computer | https://geomaticsllc.github.io/DrawMapWeb_Names/?data=us | https://github.com/geomaticsLLC/DrawMapWeb_Names |
| **DrawMapPhone_Names**: US first names, for a phone or tablet | https://geomaticsllc.github.io/DrawMapPhone_Names/?data=us | https://github.com/geomaticsLLC/DrawMapPhone_Names |

Keep the `?data=` part: it chooses the map. DrawMapPC and DrawMapPC_Names are Windows programs and have no web address.

## About DrawMapPhone

DrawMap for phones and tablets: https://geomaticsllc.github.io/DrawMapPhone/?data=maine

It is the [DrawMapWeb web page](https://github.com/geomaticsLLC/DrawMapWeb) made for touch screens. It draws the
roads, intersections, contours, trails and towns (not the other layers of the web page), with the same `DrawMap_LinesAndPoints.cfg` settings (symbols, fill colors, Find, Route).
The point symbols (`LAYERn_SYMBOL_TYPE`) are `DOT`, `SQUARE`, `TRIANGLE`, `DIAMOND`, `CROSS` and `STAR`.

Points, lines and polygons can be colored by the value of a .DBF field, with single values or with
ranges of numbers:

```
LAYER3_COLOR_FIELD=PARTY
LAYER3_COLOR_VALUES=D:BLUE:Democrat, R:RED:Republican, I:GREEN:Independent

LAYER1_COLOR_FIELD=ELEV
LAYER1_COLOR_RANGES=0-100:BLUE, 100-500:GREEN, 500+:RED
```

All the rules are in the [DrawMapWeb README](https://github.com/geomaticsLLC/DrawMapWeb#colors-by-value-color_field).

## Using it

| To do this | Do this |
|---|---|
| Move the map | Drag it with one finger, whatever tool is on (not **Wind** or Rotate; there use two fingers). **Drag** ends the other tools, and then one finger moves the map also where it goes down on the legend; tap **Drag** again to stop. |
| Zoom | Spread two fingers to zoom in, pinch them to zoom out; double-tap to zoom in; or use **+** and **−**. |
| Show the whole map | **Full** |
| Zoom to a part of the map | **Wind** (window), then drag one finger from one corner of a box to the opposite corner: the map zooms to that box. It stays on for the next box; **Cancel**, or **Wind** again, ends it. |
| Read the map scale | The scale box at the lower right, for example `1" = 4,990 ft`, or `1" = 2.5 mi` above 5,280 ft: the ground distance to one inch of screen. `LAYERn_MAX_SCALE` and `_MIN_SCALE` use the same scale, always in feet (miles × 5,280). |
| Go back to the last view | **<P** (previous), and **>N** (next) to go forward again. |
| Choose what is on the map | **Tools** → **Settings…** has a check box each for **Locator Map**, **Legend**, **Scale Bar**, **Map Scale** and **North Arrow**: checked, it is on the map; unchecked, it is hidden. The scale bar is right under the legend (beside it when the phone is on its side and the legend is too tall). The **Rotate** button goes and comes with the north arrow (a turned map stays turned). The list stays open, so several can be changed at once. The phone remembers the choices. |
| Choose the layers in the legend | **Tools** → **Settings…** → **Legend**: tap its name, not its check box, to open a list with a check box for every layer, **All On** and **All Off**. An unchecked layer is out of the legend and off the map; checked again, it is back at its place and turned on. (A layer's check box in the legend itself only turns it off or on.) The phone remembers it. |
| See where the screen is in the whole map | The **Locator** is a small map of the whole area at the lower right; the red box is the part on the screen. Tap in it, or drag the box, to move the map; the scale stays the same. Drag its gray bar to move it, double-tap the bar to put it back, and tap the small arrow to fold it to its bar. |
| Show where you are | **Tools** → **Show my Location**, or the round button with the target symbol at the lower right (above the scale box): the map centers on your location with a blue dot, zooming in to street level if the map is zoomed far out. The pale circle around the dot shows how accurate the location is. The browser asks once whether the page may use your location; the location stays on the phone. If you are outside the map's area, the map is not moved. Tap the round button again to update. Show, Follow and Track my Location each have a check box in the list: checked is on, unchecked is off. The blue dot goes away when all three are unchecked. |
| Keep the map on you as you move | **Tools** → **Follow my Location**: every few seconds the map centers on your location, at the scale on the screen. The round button is blue while it follows. Dragging the map, or going to another place, pauses it (the button turns pale); tap the round button to follow again. Zooming does not pause it. Uncheck **Follow my Location** to stop. The screen stays on while following if the phone allows it; following stops while the phone is locked or another app is in front, and goes on when you come back. |
| Draw where you go | **Tools** → **Track my Location**: an orange line is drawn where you go, and a small box shows its length and the recording time. It does not move the map; turn on **Follow my Location** as well for that. **Stop** (or unchecking it) ends the recording and leaves the line on the map; **Go On** adds to it; **Clear** removes it. **Export** saves its points as a **CSV** file (Part, Point, Lat, Lon, Time; for Excel or ArcGIS) or a **GPX** file (a GPS track for Google Earth, ArcGIS or a trail app) in the browser's downloads; Lat and Lon are decimal degrees (WGS84), and each gap in the line starts a new part. CSV times are the phone's local time, GPX times are UTC. Nothing is recorded while the phone is locked or another app is in front: the line has a gap there. The track is kept in this browser on this phone and is not sent anywhere. |
| See a feature's record | **Tools** → **ID**, then tap near a road or a point, or anywhere inside a polygon. **Close** keeps ID on for the next tap; **Cancel** in the record box, or choosing **ID** again, stops it. You can still drag the map in ID mode. For a polygon the first row is **Calculated area**, worked out from the shape (square feet, acres, and square miles from one up; holes are taken off); it is not a surveyed or deeded area. |
| Sort or copy a record | Tap the heading **Field** or **Value** in the record box: increasing, decreasing, then back to the file's order. Numbers go by size and blank values come last; the calculated area stays first, and the next record is sorted the same way. **Copy** puts the whole list on the clipboard in the order shown, with the headings as the first row, and a message says so for three seconds. |
| Save the screen as a PDF | **Tools** → **Save screen as PDF** saves the whole screen as it is, the map with its legend, scale bar and north arrow and any box open on it (a record, a route list, a profile), as a one-page PDF file named with the date and time, for example `DrawMap_2026-12-27_143005.pdf`. Open the box first, then choose it: it does not end the tool that is on. Of a long list the page has the part you see. The page has the size of the screen, so the scale in the scale box is true when it is printed at 100 percent. The file goes to the browser's downloads and is made on the phone; nothing is sent anywhere. |
| Share this view | **Tools** → **Share this View…** makes a web link that opens this map at the place, scale, turn and layers now on the screen. **Copy link** puts it on the clipboard, to paste into a message or an email; a check box marks the center of the map with a dot. Opening a link does not change the last view or the layer choices kept in that phone. |
| Fastest route | **Tools** → **Find** → **Route** → **Start-Stop**, then tap the start and the stop. The route is drawn and its streets are listed in miles; the next tap starts another route, and every route found is listed. **Multi-Stop**: tap the start, then each stop; each stop adds a leg, listed after a line with the running total, and **Done** finishes the route. **Export to Google**, under the list, opens the route as Google Maps driving directions. **End** turns the tool off; **✕** removes the route. |
| Go to a latitude and longitude | **Tools** → **Find** → **Lat-Lon…**, type them and tap **Go to**: the map centers there with a yellow dot. Latitude up to 45 and longitude 65 to 72 west (the minus sign may be left out). **Remove dot** in the same box removes it. |
| Show and copy coordinates | **Tools** → **Show** → **Coordinates…**: check **Lat-Lon**, **UTM** and/or **State Plane** (Maine) and tap **OK**, then tap a spot on the map. Its coordinates show at the top of the map and the spot gets the yellow dot. Every point tapped is copied as one list, ready to paste (a single Lat-Lon can be pasted into **Find** → **Lat-Lon…** or Google Maps). It stays on for the next tap; **Cancel** in that box ends it. |
| Measure distances | **Tools** → **Measure** → **Distance**, then tap the points one after another. Each segment shows its bearing and distance, for example `Segment 1, N 45.7388 E, 1,089 ft (0.21 mi.)`, and the running total. A **+** crosshair marks the middle of the map: drag the map to put it on the next spot, and a pale green box shows the bearing and distance to it and the total with it. **Done** finishes the measurement and leaves it on the map; the next tap starts a new one. **End** turns it off. |
| Elevation profile | With a contour layer (a layer with `LAYERn_INDEX_FIELD`, such as the Biddeford 2 ft contours in the Maine map; zoom in to 1" = 400 ft or closer to see them), Distance has a **Profile** button under **End**. It shows the heights along the line in a panel at the bottom of the map, read where the line crosses the contours: the lowest and highest point, the climb, the descent and the steepest slope (over 20 ft or more). A finger on the chart shows the height there and a red dot on the map line; a dashed stretch crosses the same contour twice. **Save CSV…** downloads the points. |
| Measure an area | **Tools** → **Measure** → **Area by Polygon**, then tap the corners. The area is shaded, and its perimeter and area are shown in feet, square feet, acres and square miles; the pale green box shows them with the crosshair as the next corner. **Done** finishes the area; **End** turns it off. |
| Open Google Maps here | **Tools** → **Show** → **Google** → **Map**: Google Maps opens at the center of the map, at about the same scale. |
| See what is at a spot | **Tools** → **Show** → **What's Here**, then tap a spot: a list shows the latitude and longitude, the height (where there are contours), the nearest street and the nearest part of the Riverwalk and Eastern Trail within 500 feet with their distances, and the town the spot is in. It ends with the layers that have nothing there. Layers that are turned off are listed too; point layers are not. A yellow dot marks the spot. To see what is where you are, use **Show my Location** and tap the blue dot. The list is along the bottom of the map, or along the top after a tap in the lower half. It stays on for the next tap; **Cancel** in the list ends it. |
| Elevation | With a contour layer (such as the Biddeford 2 ft contours in the Maine map): **Tools** → **Show** → **Elevation**, then tap a spot. Its height, worked out from the nearest contours around it, shows at the top of the map, for example `about 41.3 ft (between the 40 and 42 ft contours)`; a yellow dot marks the spot. It works at any zoom, also when the contours are not drawn. Outside the contours the height is not known. It stays on for the next tap; **Cancel** in that box ends it. |
| Street View | **Tools** → **Show** → **Google** → **Street View**, then tap a street: Google Street View opens (in a new tab, or the Google Maps app) at the point on the street nearest the tap. It stays on for the next tap (it has a check mark in the list); choose it again to stop. A tap away from every street says so in the status bar. Some browsers (Safari on the iPhone) hold the new tab back, because finding the street takes a moment after the tap; then an **Open Street View** button shows under the prompt, and tapping it opens Street View there. Only that point is sent to Google. |
| Turn a layer off or on | Tap its row in the legend (the check box shows whether it is drawn). ID ignores layers that are off. |
| Which layer is on top | The legend lists the layers in the reverse order they are drawn: the layer on top of the Legend list is drawn last, topmost, and the layer at the bottom of the Legend list is drawn first, bottommost. The order is set with `LAYER_ORDER_BOTTOM_TO_TOP` in the CFG, whatever the LAYERn numbers. To change it on the phone, hold a layer's row in the legend and drag it up or down: a black line shows where it will go, and the layer moves there when you lift your finger. The phone remembers it; drag it back to undo. See the DrawMapWeb README. |
| Hide the legend | Tap **LEGEND** (the title row, with its small arrow): the legend folds away to that row. Tap it again to open it. The phone remembers it. |
| Shorten the legend | Tap the small arrow left of a layer's name: its list of colors is hidden and only the name shows, while the layer stays on the map. Tap it again to show the list. The phone remembers it. |
| Layers shown only when zoomed in | A layer with `LAYERn_MAX_SCALE` (or `_MIN_SCALE`) in the CFG is drawn only at those scales; outside them its name in the legend is gray, and ID and MapTips skip it. See the DrawMapWeb README. |
| Get a new version | When a new version is published, a yellow bar at the top says **A new version of DrawMap (YYYYMMDD:HH) is ready**: tap **Reload** to load it, or **Later**. |
| See which version you have | **Tools** → **How to Use Program**: the last line gives the date and hour it was published (`YYYYMMDD:HH`), for example `20261220:08`; a second release in the same hour ends in `.1`, the next in `.2`. If it is earlier than the latest release, reload the page. (The computer versions show theirs with the `V` key.) |
| Help | **Tools** → **How to Use Program**. Its last line gives the version. |

- Find a street (**Tools** → **Find** → **Street…**): type a street name, or part of one, and tap **Find**. One match zooms straight to it; several are listed, and a tap on a row zooms there. The
  street is highlighted in yellow until the next Find.
- Find an intersection (**Tools** → **Find** → **Intersection…**): type two street names separated by `&`, for example
  `MAIN ST & ELM`, to zoom to where they meet. One name lists every intersection on that street.
- Find an address (**Tools** → **Find** → **Address…**): type a house number and street, for example `25 MAIN ST`, with a comma and the
  town if needed. A red dot marks the number on the street.
- Bookmarks (**Tools** → **Bookmarks…**): **New…** saves the current map view under a name, and **Mark Here** saves it under the next number and marks the center of the map with that number; tap a name
  later to zoom back to it, or tap **✕** then **Delete?** to delete it. Bookmarks are kept between sessions, so they are still there the next time
  you open the page on the same phone and browser.
- Markups (**Tools** → **Markups…**): your own points and lines, each with a text, drawn on the map in
  magenta. **New…** asks Point or Line and the text; then tap the spot (a line: tap its points, then **Done**).
  The latitude, longitude and map scale are saved with it. Tap a markup in the list to go back to it at that
  scale; **Delete** removes the one picked. Markups are kept in this browser on this phone.
- Copying a location from Google Maps: in the Google Maps app, touch and hold the spot. A pin
  drops and its latitude and longitude (for example `43.49260, -70.45340`) appear in the search
  box at the top; tap them in the panel below to copy them. On a computer, right-click the spot
  instead and click the first line of the menu. Then in DrawMapPhone tap **Tools** → **Find** → **Lat-Lon…**, paste into **Latitude** and tap **Go to**: the map centers on that spot at its
  current scale. (Google's **Share** link does not hold the location, so copy the numbers.)

The toolbar is one row of joined buttons, 32 pixels high: Full, Wind, Drag, +, −, <P, >N and **Tools**, which is blue while one of its tools is on.
Tools lists, in groups separated by lines: How to Use Program and Settings… ▸; ID, Find ▸, Show ▸ and Measure ▸; Bookmarks… and Markups…; Show my Location, Follow my Location and Track my Location; Save screen as PDF and Share this View….

- Settings… ▸ Locator Map, Legend ▸ (one entry per layer, All On, All Off), Scale Bar, Map Scale, North Arrow and Map Tips… ▸ (only when a layer has MapTips).
- Find ▸ Lat-Lon…, Address…, Street…, Intersection… and Route ▸ (Start-Stop, Multi-Stop).
- Show ▸ What's Here, Coordinates…, Elevation (only with a contour layer) and Google ▸ (Map, Street View).
- Measure ▸ Distance and Area by Polygon.

The phone has no Counts within a box, Area within time limit or Area by time rings. Choosing a tool turns the other tools off; zooming, moving the map, <P, >N, Settings, Show my Location, Follow my Location, Track my Location, Google Map, Bookmarks, Save screen as PDF and Share this View do not. A tool that is on (for example ID, Start-Stop, Distance, Street View, Follow my Location or Track my Location) has a check mark in the list.

Street names are shown along the roads, in black, when you zoom in to 500 feet to the inch on
the screen or closer. To keep the map readable, labels go on the longest straight stretches, overlapping
labels are left out, and a name is not repeated within about 3 inches. The layer settings are
`LAYERn_LABEL_FIELDS` (for example `StreetName,Suffix`, joined with spaces) and
`LAYERn_LABEL_SCALE` (feet to the inch: 500 for Maine, default 200), as in the DrawMapWeb web page.
`LAYERn_LABEL_POSITION=ON_INDEX` puts contour numbers in the index contours instead, in the line's
color with a gap in the line (`ON_LINE`: in every line; `ABOVE`: the default).
`LAYERn_HIGHLIGHT` (for example `302+:ORANGE:Over 300 ft`) draws a see-through band under the lines
whose value is in its ranges, as in the DrawMapWeb web page.

MapTips (`LAYERn_MAPTIP`): on a computer the box with a feature's fields shows when the mouse rests
on it; the phone has no mouse, so a tap shows it. With no tool on, tap a road, a trail or a
point of a layer with MapTips: a small box shows the fields, for example `MAIN ST`. Its text is small (72% of the other text), so the box covers little of the map; a long text goes on over more lines. A finger is not as
exact as a mouse, so a tap reaches at least 4 mm on the screen (or 10 feet on the ground, if that is farther). A point within that reach, such as an intersection, comes before the road it is on. It goes at
the next touch or when the map moves; a double-tap still zooms in. **Tools → Settings… → Map Tips…** (there only
when a layer has `LAYERn_MAPTIP`) lists those layers with a check mark for each one that is on, and
**All On** and **All Off**; the speech bubble after the check box in the legend does the same (gold: on,
white with a red slash: off). The choice is kept in the phone's browser, one set per data set. The
settings are in the [DrawMapWeb README](https://github.com/geomaticsLLC/DrawMapWeb#maptips-maptip).

Route uses the road network file (`ME_E911ROADS.rgraph`, about 31 MB) built by the Windows DrawMap.
It is downloaded the first time a Route tool is chosen, not when the map opens.

The phone has no keyboard, so it has no keyboard shortcuts and no **Shortcuts…** entry in its Tools list.
The computer versions (DrawMapPC and DrawMapWeb) have both: see
[Keyboard shortcuts](https://github.com/geomaticsLLC/DrawMapWeb#keyboard-shortcuts) in the DrawMapWeb README.

Bookmarks, markups, the layers turned off or folded in the legend and the last map view are kept in the phone's
browser, one set per data set. The map opens where you left it. They are not shared with the
computer version or with other phones.

Shape files in UTM, Web Mercator, or State Plane (Transverse Mercator, for example
NAD_1983_StatePlane_Maine_West_FIPS_1802_Feet) are drawn; the projection is read from the .PRJ file.

## Layer numbers and order

The Maine map has 6 layers, in the same order as DrawMapPC and DrawMapWeb. The first is drawn on top and is the first row of the legend:
intersections (LAYER1, drawn at 1" = 1,500 ft and closer: `LAYER1_MAX_SCALE`), roads (2), contours (3), Riverwalk and Eastern Trail (4), Clifford Park trails (5) and towns (6).
The numbers differ from the other two apps, which have more layers, so go by the Shape file's name when you copy a setting.

## Riverwalk and Eastern Trail

The trails in Biddeford (LAYER4) are brown lines. The MapTip shows the branch.

## Data

This site has no map data of its own. `?data=maine` reads the files published with the DrawMapWeb
page (`DrawMapWeb/data/maine/`; this site's `data/maine/files.json`, written by
`tools\make-manifest.ps1`, lists them with their addresses there), so both sites always show the
same data: update the data there only, then run `tools\make-manifest.ps1` here. The phone downloads the .shp files (136 MB for Maine, about 70 MB as
GitHub sends them compressed), so Wi-Fi is better than a cellular connection the first time. The .shx files are not used.

The map shows as soon as the small layers are read (about 4 MB). The layers with a .shp file over 8 MB (the roads and the
Biddeford contours) follow one after the other while the map can already be used: the status bar says `loading...` for them,
and Elevation and Profile turn on when the contours are there. A tool that needs such a layer (**Find** → **Street…** or **Address…**) waits
for it. These big layers must lie inside the area of the small ones, which sets the full map view.

The browser keeps the .shp files, so a later visit does not download them again unless they have changed (`files.json` has a
hash of each). Clearing the browser's data for the site, or a phone short of space, removes them; they are then downloaded again.

ID and MapTips read only the one record they need from the .dbf file, but the first search with Find → Street, Intersection or Address reads the whole .dbf file of its layer (about 73 MB for the roads,
23 MB for the intersections). The
street names for the labels come from a small names file, `ME_E911ROADS.labels` (about 0.8 MB),
written by the Windows DrawMap, so the roads .dbf file is not downloaded to draw the labels.

The one file kept here is `data/maine/DrawMap_LinesAndPoints.txt`: it wins over the DrawMapWeb copy,
so the phone's settings can differ from the web page's. Like that copy it has a commented-out stub
line (starting with an apostrophe) for each newer setting, for most layers, for example
`'LAYER1_MAPTIP_FORMAT={RD1} & {RD2}`, `'LAYER1_MIN_SCALE=` and `'LAYER1_MAX_SCALE=`; they change
nothing until the apostrophe is removed and a value filled in. The phone has no Counts within a box,
so it reads the `COUNT_GROUP` and `COUNT_SUM` stubs but does not use them. After changing the file,
run `tools\make-manifest.ps1` and publish.

`LAYERn_WHATS_HERE` lists the .DBF fields What's Here shows for a layer, each with a word before it if you like (`LinkID:Map-Block-Lot`);
`CALC_ACRES` is the area calculated from the shape. `LAYERn_WHATS_HERE_LABEL` is the word that starts its line. Without them it shows the
layer's MapTip, or else a name field.

Phones cannot open folders. On a computer, **Open Folder…** on the start page opens your own folder of Shape files
as in the DrawMapWeb web page.

## Testing on this computer

```
powershell -ExecutionPolicy Bypass -File tools\devserver.ps1 -Port 8768
```

Then open http://localhost:8768/?data=maine. The test server serves the sample data from
`..\DrawMapWeb\data` at `/DrawMapWeb/data/`, as GitHub Pages does. In Edge or Chrome, press F12 and turn
on the device toolbar (Ctrl+Shift+M) to see a phone-sized screen.

After changing a .js or .css file, run `tools\set-version.ps1` so phones load the new files instead
of the old ones. It also writes the date and hour of publishing, which the page shows at the end of the help.
