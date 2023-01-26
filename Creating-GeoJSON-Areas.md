The BTC Map API uses [Areas](https://github.com/teambtcmap/btcmap-api/wiki/5.-Areas) to calculate stats for Communities and Countries.

Originally, these areas were simple rectangles but we are now moving to polygons using the [GeoJSON](https://geojson.org/) format. All of the areas need tagging with these new polygons in order to provide more accurate data.

## GeoJSON polygon creation process

### 1. Find your area

Go to [openstreetmap.org](https://www.openstreetmap.org/) and search for your area (town, city, country). You'll see the relation ID on the left side and also in the URL .

![image](https://user-images.githubusercontent.com/87125117/210767370-67d33bb8-c298-4e09-91fe-b2b8817aed26.png)

### 2. Create your detailed polygon

Go to [polygons.openstreetmap.fr](http://polygons.openstreetmap.fr/) and enter the ID of the relation.

Or just go directly to [http://polygons.openstreetmap.fr/?id=RELATIONID](http://polygons.openstreetmap.fr/?id=).

This will create a very detailed polygon with potentially thousands of points depending on the geography of the area.

![image](https://user-images.githubusercontent.com/87125117/210771248-fbb39006-1208-4c14-849f-55ad3bcbae03.png)

Click on the `GeoJSON` link on the top (most detailed) entry in the table and copy all the text to your clipboard.

### 3. Create your simplified polygon

Go to [https://mapshaper.org/](https://mapshaper.org/) and paste the text into the top area as directed, then click `import' and your area will be displayed.

Now click `Simplify` in the top right corner then click `Apply` in the pop up window. You will now see a slider that you can use to simplify

You are looking for no more than 150 points, but it's all dependent on the complexity of the poly you are working on.

When you are happy with the polygon you can export it as a GeoJSON.

### 4. Validate using GeoJSON linter

Go to [geojsonlint.com](https://geojsonlint.com/) and paste your GeoJSON into the textarea. Click the blue **Test GeoJSON** button. Any errors that need to be fixed will display in a popup modal. Once the code is valid there will be no errors and the area will be displayed on the website. If you receive the `Polygons and MultiPolygons should follow the right-hand rule` error you can visit [this website](https://mapstertech.github.io/mapster-right-hand-rule-fixer/) to 'Rewind' and generate a new file.

You may also need to remove the outer 2 layers, which are often superfluous.

`{"type":"GeometryCollection","geometries":[` and the ending `]}`.

### 5. Update the Issue

Either make a pull request to the [GH GeoJSON](https://github.com/teambtcmap/btcmap-data/tree/main/communities/GeoJSON) directory (preferred) and link to it from the [Issue](https://github.com/teambtcmap/btcmap-data/issues?q=label%3Acommunity-submission+) or save and attach the file as `community-name.json.txt` to the relevant [Issue](https://github.com/teambtcmap/btcmap-data/issues?q=label%3Acommunity-submission+).

Please also add `population` and `population:date` information for the area in question. Wikipedia is a usually a good source for this for larger areas. Sometimes OpenStreetMap has this information too. Otherwise, contact the community and ask!

### 6. Fin

One of the Admin team will make the update in the BTC Map DB.

Some of the information on this page was sourced from [this blog](https://peteris.rocks/blog/openstreetmap-administrative-boundaries-in-geojson/) by Pēteris Ņikiforovs.