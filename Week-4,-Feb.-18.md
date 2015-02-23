**Mapping:**
Map: The Most Common* Job In Every State
http://www.npr.org/blogs/money/2015/02/05/382664837/map-the-most-common-job-in-every-state
* Might be too informative, causes the readers to think. -- Rachel Glickhouse

Airbnb: New York City
http://insideairbnb.com/index.html
Airbnb affects the city's housing supply and affordability. Explore the key variables of Airbnb use and how it impacts your neighborhood.
* don't know places available anytime, will take renters. 
* Reporting has been thin and awful. 
* data scraped from airbnb, downloaded information from listings. 
* Do some more reporting on airbnb on communities. 

Data scraping: under “view page source” you can see some of the structured info
Continuous data should have a color gradient
vs. Categorical data - don’t belong on a gradient, but colored based on the category
Redoing map
Watch Drought Take Over the Entire State of California in One GIF
http://www.motherjones.com/blue-marble/2014/07/watch-drought-take-over-entire-state-california
* It's a little clunky. 
* but walks through the California drought. 
* how the drought has spread. 


Graphic: Aftermath of Japan earthquake and tsunami
http://www.telegraph.co.uk/news/worldnews/asia/japan/9134487/Graphic-Aftermath-of-Japan-earthquake-and-tsunami-and-Fukushima.html
* how is the drought now after not looking at it for awhile
* but doesn't let you go back. Makes you think too much. 
* Sometimes the coolest way isn't the best way to provide info. 

http://www.wnyc.org/story/304422-new-york-remade-city-more-desirable-ever-also-too-expensive-many/
* "Near the beginning of his three terms in office, Mayor Bloomberg made two promises: He'd pump billions into affordable housing. And he'd do everything he could to make the city more desirable. He kept both promises."
* You see gentrification. 
* In Staten Island, rent and income are modest.
* Lower Manhattan are dramatically higher. 
* Disparagement between rent and income. 
* rent and income can be high. rent and income can be low. explaining why certain areas are blue. 
* colors are very close -- Adrielle. Contrast is important. Betsy Bagel. 

http://xkcd.com/977/


Kind of mapping: 
Map points. Inside Airndb 
Map lines. No newsroom 
Map polygon -- closed shape. Community boards. 

**Points, Shapes and Lines**

**Mapping Points**
“Geocoding” refers to the process of identifying an individual latitude/longitude pair for an address or other location description. To actually plot a location on a map, you need the location’s latitude and longitude. 219 West 40th Street means nothing without coordinates.

Geocoding is actually challenging because there aren’t good, free resources for doing batch jobs, where many addresses are geocoded at once. My Geocoding Tip Sheet includes some helpful resources, but many city data sources actually include coordinates, so double check that, first.

If you’re committed to mapping points, you may need my help geocoding them.

**Mapping Lines**
No student has ever pitched me a compelling map that features lines rather than shapes or points. I did a project that drew out flight maps showing how far from home every prisoner incarcerated in Florence, CO is, but I pitched that, so it doesn’t count. To draw that map I had to take a crash course in rendering lines. If you’re excited about doing something like this, great! But you’re going to need to install R and walk through Nathan Yau’s tutorial before you do anything else. And that’s not where I’d start learning how to make a map.

**Mapping Polygons**
Zipcodes, council districts, police precincts – these are all polygons. Most of your maps will be in polygons. These polygons are defined in (usually) one of two specialized file formats – a “Shapefile” or a “KML” file. The syntax of the file types varies, but they contain basically the same information – the polygon called “Bronx CB 04” is defined by this series of lat/lon pairs. My Shapefiles Tip Sheet has some excellent resources for finding shapefiles, especially within New York City.

Often (usually) your data won’t include a shapefile. If you have High School graduation rates by school districts, and you want to map those, you need to find a shapefile that describes the outline of each school district, and then you need to combine that shapefile with your data, by identifying a column that the two tables have in common. 


Walking Through It

![](http://amandabee.github.io/CUNY-data-skills/assets/cartodb/BLS2014-03-06.png)
BLS Map of workplace fatalities

**Colors should be on a radiant. **

Bls fatalities:

Calculate fatalities per 100,000 residents? =(B1/C1)/100000

Find a US State Shapefile.

Upload both to CartoDB. What do they have in common?

Merge them. You can merge your fatality data into your us_states table:

UPDATE us_states SET bls_fatalities_per_100k = fatalities_per_capita.fatalities_per_capita
FROM fatalities_per_capita
WHERE us_states.name = fatalities_per_capita.state

Or you can merge state outlines into your BLS data table:

UPDATE bls_fatality_2011
SET the_geom = us_states.the_geom
FROM us_states
WHERE us_states.state = bls_fatality_2011.state

Advanced Queries

Where CartoDB really shines is when you plug into its underlying postGIS database. For instance … you can use ST_Union to merge two shapes (or polygons) into a single shape. For instance, if … hypothetically … you had county by county data on asthma rates in New York State, but only one line for “New York City” rather than data for each borough, and a shapefile with county outlines, you’d need to figure out how to create a single polygon of all five boroughs. Which you’d do about like this:

INSERT INTO ny_counties (county) VALUES ('New York City')

This INSERT query will add a new row to your ny_counties table, with “New York City” listed as value in the county column. INSERT will change your data by adding rows.

SELECT * FROM ny_counties WHERE county IN ('Kings', 'Queens', 'Richmond', 'Bronx', 'New York')

This SELECT query will not alter your data. It will select all the rows in a table called ny_counties where the county name (or the value in the county column) is in the list. This is a sanity check, it will let you see wether or not the next query is going to work.

UPDATE ny_counties SET the_geom = (
	SELECT ST_Union(the_geom) FROM ny_counties 
	WHERE county IN ('Kings', 'Queens', 'Richmond', 'Bronx', 'New York')
) WHERE county = 'New York City'


Number of fatalities per a certain rate of population.
In Excel, you click on line between c and d. 
Then, add, =b2/c2*100,000

Sorry all, I'm lost from US State Shapefile and on. Therefore, with Cartodb mapping, there's no addition notes.

Shapes
ne_50m_admin_1_states.name

If your table, {data_table} has a column named {column_b} and your geometry table, {shape_table} has a column named {column_a} and the content in {column_a} matches the content in {column_b} your update query will look like this: 

UPDATE {data_table}
SET the_geom = {shape_table}.the_geom
FROM {shape_table}
WHERE {shape_table}.{column_a} =  {data_table}.{column_b}

http://placehold.it/

http://placehold.it/300&text=placehold.it+rocks!

http://placehold.it/300&text=map+of+nyc+schools

![Title of Image](http://placehold.it/300&text=map+of+nyc+schools)

http://imgur.com/

For Homework:
* Identify 1 data set that you’d like to map
* What geometry you’ll need: e.g.: US States, school districts, etc.
* points = addresses, shapes = states on a map, line = street (e.g. one way streets) <- lines are uncommon
* post on Tumblr the data you want to map
* Once you make the map, add the link (from “Get the Link”) to your Tumblr post
* Storyboard Pitches
* consider it a super rough draft
* add a 2nd file to your initial gist called storyboard.md
* throw out the .html file for now
* give  a structure or general flow of your profile
* if you need placeholder images: http://placehold.it/
* Markdown for inserting an image:  ![Title of Image](http://placehold.it/300&text=map+of+nyc+schools)
* Imgur to upload image into your storyboard
* Work with partner to start digging into data
* March 4 we will pitch data driven stories with different partners















