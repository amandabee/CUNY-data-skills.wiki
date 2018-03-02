# Class Notes

## Assignments
Amanda was envisioning the community profile to follow a similar idea [as they did in this SIPA class](https://sipa.columbia.edu/news-center/article/spotlight-humanitarian-communications). After Hurricane Sandy, they went to the community, found out how they were getting information, learned about their challenges for information access, and looked at ways to intervene.

While academics tend to produce [more dense reports on communities](http://www.academia.edu/3419934/Community_health_needs_assessment_for_New_York_City_Housing_Authority_Far_Rockaway_Housing_Complexes), we should think about data in the service of understanding a community that needs to get information. We should also be thinking about community as an audience. Some of our pitches are somewhere between a community profile and a data-driven story. Plus, there is a difference between a community and an audience.

##Troubleshooting Maps

_Mapping Population_

Taking a look at the [Irish ancestry map](http://seanfrancisdevlin.cartodb.com/viz/7bd90550-bc4e-11e4-9e68-0e853d047bba/public_map), we can see that it could be normalized to the population so that we're not just looking at overall population trends. Looking at this [black population map](https://camo.githubusercontent.com/1d19e2762f69e799fda1d20e903c45d26836973c/687474703a2f2f737461746963312e73717561726573706163652e636f6d2f7374617469632f3533383132393533653462303263613861393334656562662f742f3534323832393239653462306532643430646463333866662f313431313931383132323334302f3f666f726d61743d37353077), we see a clear trend since it is measured by percentage of the total population. It's also broken down by county, which gives us a clearer picture. One example of using counties vs. states is an [electoral map](http://www-personal.umich.edu/~mejn/election/2008/). You can see a different trend this way, or by using a gradient to show who won by a majority.

_Geocoding_

We took a look at the [NYC mental health facilities](http://adrieleparker.cartodb.com/tables/ny_facilities/public) map and decided to geocode it. We need lat/long coordinates for each address that we map. [Here are the tips for doing geocoding](https://github.com/amandabee/CUNY-SOJ-data-storytelling/wiki/Tip-Sheet:-Geocoding).

We want the [address batch option](http://geocoding.geo.census.gov/geocoder/locations/addressbatch;jsessionid=Lx20JnsPdcJNmSFj9phdgGJVHBRqDsHyvf9NG58wXtQdctflS3jc!1923965998?form) on the Census. They want 5 columns. So we're going to whittle down our Excel file to get that. First, we sorted by zipcode, and then got rid of the messy data at the bottom.

Next, we played with this formula in the last column of our spreadsheet: =CONCATENATE(A1,"boo",B1)
Then, we narrowed down our file to 6 columns, and then used the concatenate formula and a boolean formula to combine the zipcode columns. Finally, we used this formula: =IF(H2,E2,G2) to get our final zipcode column. We also tested using a nesting formula: =IF(ISBLANK(F2),E2,CONCATENATE(E2,"-",F2))

We took our final zip codes by pasting special/values to create a new column. Then we added an id column in column, starting with 1 and dragging down.

Then we uploaded our file to the Census using the [address batch option](http://geocoding.geo.census.gov/geocoder/?form).

_CartoDB Legends_

We took a look at [Pedro's map](http://pedroburgos.cartodb.com/viz/a87f0608-bc40-11e4-8a59-0e853d047bba/public_map) to edit the legend. We want to use these maps to tell a story. We can edit the title and description to give context. For next week, add a title and description to your map.

Make sure you add hover windows, under info windows. You can change the title windows right above the titles. You can also edit this in the HTML under the h4 tags. If you have points, such as addresses, you may want it to look like {city}{state}{zip} IF you want city names, you may need to add a layer of a second map on top. [Here's a good example](http://www.nytimes.com/2015/02/24/upshot/more-new-jobs-are-in-city-centers-while-employment-growth-shrinks-in-the-suburbs.html?ref=topics&abt=0002&abg=0) of what to put in the description.

If you filter your data and go to SQL, you can start to understand the code:
SELECT * FROM bls_fatalities_2011 WHERE (workplace_fatalities_2011 >= 370 AND workplace_fatalities_2011 <= 433) You can edit this query.

## Next Week
Our next big assignment is that we're going to work on a pitch for a data-driven story. Here's the [full homework assignment](http://amandabee.github.io/CUNY-data-skills/assignments/week05.html):

PITCH: In contrast to your community profile, your data driven story should be current and newsworthy and you only need 2-3 data sources. Work with a partner, post your pitch as a Gist and add the URL to the class assignments page.
One option is to brainstorm and post on Tumblr, so that we can pick partners based on story of interest.

COMMUNITY PROFILE: We’re going to start playing with charting tools next week so keep working on getting data (not PDF images of data…) that you’ll use in your profile, and bring at least two tables that are already in spreadsheets to class.

MAP: Clean up your map. Add tidy hover windows, give it a title and subtitle with some context and embed it in an HTML Gist. Add the URL to the class assignments page. Also, add a source.
