##Troubleshooting ChartBuilder##

(Amanda will look into how to fix rounding up to the nearest whole number for percentages)

You can take the text and drag it to exactly where you want it on the chart (just hover over text to move)

Chartbuilder does a nice job of giving us small multiples if we want them
Be sure to send questions ahead of time so Amanda can help troubleshoot in class

##CartoDB Maps##

In our next phase we will start telling stories and incorporate into community profiles or data driven stories

Need to include descriptions of what and WHY we are looking at maps, numbers, etc.

You can turn off a lot of features on CartoDB

On the share screen you can turn off the search boxes, share this map, full screen, etc (recommended to turn off)

Be sure to look for ways to turn off all the extras 

##Readings##

Stick to the most important pieces of data you want to show (it doesn’t need to be fancy)

Our goal here is to clarify complex stories, not here to create immersive experiences

Simplify vs Clarify

Keep in mind what is the point of that and clarify the point

Will someone get the core take away from what we are trying to say?

Keep in mind what we are trying to encode in the data

If you find yourself having to explain how to use the graphic it might be too complicated

##**Chartsnthings Blog**##

http://chartsnthings.tumblr.com/post/36904562002/choosing-the-best-form

This blog does a good job of walking us through the process

Ex. What are we trying to convey and is this conveying it?

These are good examples of maps and why we need them:

http://freegreentea.info/talks/2014/JohnJay/#/4/1
http://freegreentea.info/talks/2015/Ravitch/#/2
http://freegreentea.info/talks/2015/Ravitch/#/3/5

###San Francisco Public Press###
- Being able to see the numbers and see them broken out makes sense for the story
http://freegreentea.info/talks/2015/Ravitch/#/2/6

![Imgur](http://i.imgur.com/ZM3t48e.png)
 
###Public Housing in Chicago###
- Example of an easy breakdown to take a look at
http://freegreentea.info/talks/2015/Ravitch/#/3/5

![Imgur](http://i.imgur.com/vEKwV5Z.png)
 
###Residential Investment Chart###
- Upshot charts are nice and clean
http://freegreentea.info/talks/2015/Ravitch/#/3/7

![Imgur](http://i.imgur.com/f3rFUIg.png)
 
##HTML##
Copy html code from gist to text wrangler (be sure it’s plain text) then save doc as a .html

Right click and open in safari or firefox

Always have an opening and closing tag

They have attributes and values

Should start and end with HTML tags

It also has a head tag

####**Fixing broken html**####

Ex. Christina’s map 

https://gist.github.com/cristinafurlong/7583f272067804c118f3

Click on Revisions tab (upper right hand corner)

Revision track can help you see what you changed when you broke the html

##Git##

Make time to go through the following for github tutorials

1.) https://try.github.io/levels/1/challenges/1
2.) https://digitalfellows.commons.gc.cuny.edu/2015/03/10/intro-to-github-part-i/
3.) https://18f.gsa.gov/2015/03/03/how-to-use-github-and-the-terminal-a-guide/

##Bootstrap##

CSS – Cascading style sheets

CSS handles what you see on the page

####Templates:####
https://github.com/amandabee/CUNY-SOJ-data-storytelling/tree/master/lecture%20notes/bootstrap

####Basic bootstrap HTML:####
https://github.com/amandabee/CUNY-SOJ-data-storytelling/blob/master/lecture%20notes/bootstrap/basic_bootstrap.html

*Look at raw HTML and copy to text wrangler

*Add “http:”  in lines 10 and 13 after href= 

Example:

*Original
[<link rel="stylesheet" href="//netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css">]

*Updated
[<link rel="stylesheet" href="http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css">]

*Save as .html then right click doc and open in safari or firefox
file:///Users/ericasoto/Desktop/untitled%20text%202.html

####Grid:####

https://github.com/amandabee/CUNY-SOJ-data-storytelling/blob/master/lecture%20notes/bootstrap/grid.html

*Take lines 30 – 44 and paste into your original html document on line 33 before closing tag <ydiv>

In any row you can create columns as long as they add up to 12
[<div class="row">		
	<div class="col-md-4">
		<ydiv><div class="col-md-8"><ydiv>]

####Bootstrap resources:####
http://getbootstrap.com/css/
http://getbootstrap.com/components/#jumbotron

##Assignment for next week:##

1.) Read selections from Tufte, Quantitative Display of Information: pages 91-105, 176-190. (available on ereserve, pass isdataviz15).

2.) Work with your partner to storyboard out your Data Driven Story pitch. Use a Bootstrap template and work together to get at least one actual chart or map into the Storyboard. Add your storyboard URL to the assignments document.

3.) Take another pass at charting data you need for one of your current projects. Use Charted, RAW or ChartBuilder, and add it to an HTML Gist, with a title, source and a few lines that give it context and tell the reader what you see in these numbers.
Add your bl.ocks URL to the assignments document.

4.) Subscribe to To Melody Kramer’s newsletter. http://www.tinyletter.com/melodykramer

5.) Walk through one of the github tutorials
