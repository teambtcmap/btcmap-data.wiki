The BTC Map API uses [Areas](https://github.com/teambtcmap/btcmap-api/wiki/5.-Areas) to calculate stats for Communities and Countries.

Originally, these areas were simple rectangles but we are now moving to polygons using the GeoJSON format. All of the areas need tagging with these new polygons in order to provide more accurate data.

## GeoJSON polygon creation process

### 1. Find your area

Go to [openstreetmap.org](https://www.openstreetmap.org/) and search for your area (town, city, country). On the left side and also in the URL you'll see the relation ID.

![image](https://user-images.githubusercontent.com/87125117/210767370-67d33bb8-c298-4e09-91fe-b2b8817aed26.png)

### 2. Create your detailed polygon

Go to [polygons.openstreetmap.fr](http://polygons.openstreetmap.fr/) and enter the ID of the relation.

Or just go directly to [http://polygons.openstreetmap.fr/?id=RELATIONID](http://polygons.openstreetmap.fr/?id=).

This will create a very detailed polygon with potentially thousands of points depending on the geography of the area.

![image](https://user-images.githubusercontent.com/87125117/210771248-fbb39006-1208-4c14-849f-55ad3bcbae03.png)

### 3. Create your simplified polygon

You can simplify your polygon by changing the X, Y, Z values. Set all values to `0.001` and press Submit.


### 4. Correct and verify your simplified polygon

Go to [geojson.io](https://geojson.io/#new&map=2/0/20) and paste in the GeoJSON created in Step 3. This will normalise the GeoJSON into the proper format and you can verify it visually.

### 5. Remove whitespace

Run the GeoJSON through a tool like [Code Beautify - Remove Whitespace](https://codebeautify.org/remove-whitespace) or [Code Beautify - JSON Beautify/Minify](https://codebeautify.org/jsonviewer) to remove erroneous whitespaces.



This information was sourced from [this blog](https://peteris.rocks/blog/openstreetmap-administrative-boundaries-in-geojson/) by Pēteris Ņikiforovs.