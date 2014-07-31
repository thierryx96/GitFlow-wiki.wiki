## Tools

paint.net

[Maptiler 1.0 beta 2](https://drive.google.com/file/d/0B38xYH01X8IjTGM0RnpDY016dFk/edit?usp=sharing) - this version is required, new versions have size restrictions

## Process
1. Download the jpg file
2. Open it in paint.net and crop any white borders.
3. Save the modified image to the engineering drive
4. Get someone with access to arcmap to georeference the image

The output should be a jgw file (a world file)

Try using any client provided world files (jpw file) once. If there are any issues like freezing maptiler or the wrong location shows up, delete them and use ESRI ArcMap to make the world file. It could be a weird SRS that maptiler does not support.

ESRI ArcMap can provide a world file for the image. The world file output should use a WGS84 SRS and decimal degrees specified in the last two lines of the world file (see http://en.wikipedia.org/wiki/World_file for what each line means)

The world file should look similar to this:

5.3093149291162845e-006

-3.7381531882832333e-009

-2.0757005053222283e-008

-4.5014313211941427e-006

150.88289905829728

-32.317115905783275


5. Put the world file in the same directory as the jpg file.
6. Open maptiler, pick spheical mecator and continue
7. add the file and continue
8. select wgs84, click preview the map reference with this srs and check it looks ok, then continue
9. select a zoom level if you have experience in what looks best, the defaults are usually ok, then continue
10. the defaults should be fine for the next 3 screen, click continue three times.
11. hit render, and do something else while you wait a few hours.
12. zip up the resulting folders and the tilemapresource.xml file that maptiler produces
13. copy it to the companies document directory and unzip it
14. open the config tool and update the company basemap time