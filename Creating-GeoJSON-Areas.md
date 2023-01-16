The BTC Map API uses [Areas](https://github.com/teambtcmap/btcmap-api/wiki/5.-Areas) to calculate stats for Communities and Countries.

Originally, these areas were simple rectangles but we are now moving to polygons using the [GeoJSON](https://geojson.org/) format. All of the areas need tagging with these new polygons in order to provide more accurate data.

## GeoJSON polygon creation process

### 1. Find your area

Go to [openstreetmap.org](https://www.openstreetmap.org/) and search for your area (town, city, country). You'll see the relation ID on the left side and also in the URL .

![image](https://user-images.githubusercontent.com/87125117/210767370-67d33bb8-c298-4e09-91fe-b2b8817aed26.png)

Whilst you're on this page grab the population data (`population` and `population:date`) under `Extra Tags'. We'll need it for the final step.

### 2. Create your detailed polygon

Go to [polygons.openstreetmap.fr](http://polygons.openstreetmap.fr/) and enter the ID of the relation.

Or just go directly to [http://polygons.openstreetmap.fr/?id=RELATIONID](http://polygons.openstreetmap.fr/?id=).

This will create a very detailed polygon with potentially thousands of points depending on the geography of the area.

![image](https://user-images.githubusercontent.com/87125117/210771248-fbb39006-1208-4c14-849f-55ad3bcbae03.png)

### 3. Create your simplified polygon

You can simplify your polygon by changing the X, Y, Z values. Set all values to somewhere between `0.001` & `0.005` and press Submit.

You are looking for no more than 150 points, but it's all dependent on the complexity of the poly you are working on.


### 4. Correct and verify your simplified polygon

Go to [geojson.io](https://geojson.io/#new&map=2/0/20) and paste in the GeoJSON created in Step 3. This will normalise the GeoJSON into the proper format and you can verify it visually.

### 5. Minify (remove whitespace)

Run the GeoJSON through [Code Beautify - JSON Minifier](https://codebeautify.org/jsonminifier) to remove erroneous whitespaces.

### 6. Validate using GeoJSON linter

Go to [geojsonlint.com](https://geojsonlint.com/) and paste your GeoJSON into the textarea. Click the blue **Test GeoJSON** button. Any errors that need to be fixed will display in a popup modal. Once the code is valid there will be no errors and the area will be displayed on the website. If you receive the _Polygons and MultiPolygons should follow the right-hand rule_ error you can visit [this website](https://mapstertech.github.io/mapster-right-hand-rule-fixer/) to 'Rewind' and generate a new file. At this point you can move onto the final step below.

### 7. Save & attach the file to the Issue

Save and attach the file as `name.json` to the relevant [Issue](https://github.com/teambtcmap/btcmap-data/issues?q=label%3Acommunity-submission+) and re-open that issue. Don't forget to add the population data.

### 8. Fin

One of the Admin team will make the update in the BTC Map DB.

Some of the information on this page was sourced from [this blog](https://peteris.rocks/blog/openstreetmap-administrative-boundaries-in-geojson/) by Pēteris Ņikiforovs.