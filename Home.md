# Lost in the Data:
## Introduction to Data Pipelines through Edward P. Jones's _Lost in the City_

Think about what questions you might want to answer and construct a spreadsheet that allows you to capture the information you'll need about the next. [note for us: it might be good to begin this whole process with a demonstration of why it's useful to put stuff in a spreadsheet or database in the first place.]
Steps and explanations here
Use Shawn Averkamp presentation to talk about data design 
[include side note on relational database design: inefficiency of entering the same data twice]
Add information to the spreadsheet. Do a small number of entries at first to test out the rest of this process, so you can edit the spreadsheet or the workflow before they become a lot harder to change later.
Steps and explanations here
Steps and explanations here
Concatenate the spreadsheet data to produce a single column of geographical information.
Concatenate is a function in Excel that combines the contents of multiple cells into a single cell.
In Excel make sure that the columns are in the standard order for geographical information, for example, from left to right:  building number, street, city, country, etc. 
Create a new column for the cumulative geographical information. In the first cell of the column, type: =CONCATENATE. Click on the CONCATENATE function that appears when you begin typing. 
Now to enter the data for the function, you will want to list the columns in the order you want them to appear. To do this, click on the cell you want to appear first, then type a comma: , --commas separate the different elements you are combining. 
Because we want actual commas to appear in the list, you will need to add quotation marks around commas that you want to appear in the new cell. Type a quotation mark, then a comma, then a space, then another quotation mark: “, “
(What’s happening here is that the comma is meaningful to Excel within the concatenate function: it means “and now I will add a new element to be concatenated.” So if you want the output to include a comma, you need to say, essentially, “Seriously, Excel, I need an actual comma: quote, comma, unquote.”)
For example, if you want cell A2 information and cell B2 information separated by a comma in the final concatenated cell, you use commas and quotes thusly: 

	
Continue to add all of the cells into the concatenate function by repeating step d. 
Your spreadsheet should look something like this:

Once you have entered all of the necessary cells in the first row, press enter. You should now have a cell that lists all the geographic data in the order you specified.
See cell F2 below:

To add the data from the other rows to this same column, make sure you have clicked on this concatenated cell. The cell should be outlined in green and in the bottom right hand corner there should be a small green square. Click on this square and drag the cursor down as far as your last row. 
Your column should now contain a list of addresses, like this:

The extra commas in a row merely indicate that the address does not include certain elements, such as a building number or street name. These commas should not impede Google Maps’ ability to read the addresses. 
Congratulations! You have now concatenated your data into a single column of geographical information.


Move the spreadsheet into OpenRefine.
Download OpenRefine from here. Under the heading 2.7, choose the right download for your operating system. 
Once you have downloaded and opened the application, you should be on the tabs “Create Project” and “This Computer.” Click on “Choose file” and choose your Excel spreadsheet. Then click “Next.”
If for some reason your spreadsheet lists many blank rows and says “1001 rows” (and you don’t have that many rows of data), then unclick the box that says “Store blank rows.”

Click “Create project.”


In OpenRefine, use the Google Maps API to give you latitude and longitude information for each point. (This process is called "geocoding.")
The columns all have a little triangle to the left of the column’s name. Click on the triangle for the column that has your geographic data. Hover over “edit column” and then click on “Add column by fetching URLs…”
Type a title for the new column name in the area marked. In the box that gives the “Throttle delay,” change the value from 5000 to 500. In the box with the heading “Expression,” copy and paste this text: "http://maps.google.com/maps/api/geocode/json?sensor=false&address=" + escape(value, "url"). Click “Ok.”
Here are the changes you should be making:

Explanation of what’s happening?
You should now have a column with a lot of information. 
The column should look something like this:

Now we want to extract from the data only the longitude and latitude numbers. To do this, click on the triangle for the column of new data, hover over “edit column,” and click “Add column based on this column…” 
Type a title for the new column name in the area marked. In the box labelled “Expression,” copy and paste this text: with(value.parseJson().results[0].geometry.location, pair, pair.lat +", " + pair.lng). Click “Ok.”
Here are the changes you should be making:
Explanation of what’s happening?
You should now have a column that lists longitude and latitude coordinates.
Your column should look like this:
			

Now we need to split the longitude and latitude into separate columns so that Carto can read the data. Click on the triangle for the column that has your coordinates, hover over “edit column,” and click “Split into several columns...”
Make sure that it says the column will be split by the comma, and press “Ok:”

Your column should now be split into two columns, one for latitude and one for longitude.
You columns should look like this:


Carto requires that the columns of geocoding information have the titles “latitude” and “longitude.” Thus, change the name of the first column by clicking on its triangle, hovering over “edit column,” clicking on “Rename this column,” and typing in latitude. Retitle the second column longitude by following the same step. 
Export your file in OpenRefine by clicking “Export” at the top right of the screen and then clicking “Comma-separated value.” Congratulations! You now have geographical data that you can use in Carto. 
Move the spreadsheet from OpenRefine into Carto to map your points.
Create a Carto account from this link.
Once you have create an account, click on “New Map.” Click on the tab “Connect Dataset.” You can either drag and drop your file or click on “Browse” and choose your file from there. After you have selected your file click on “Connect dataset.” 
You should now have a map with your data points, and you are ready to style and manipulate your map.
Do something in Carto to visualize and manipulate the points to test what you've got. [We haven't figured this one out yet. ]
Steps and explanations here
Steps and explanations here



I’m wondering if we should explain that the following steps are options/suggestions but not necessarily required. For example, students may not need to create points, lines, or polygons.


Creating points, lines, and polygons:
These are essentially drawn onto the map. However, you can also add such elements by uploading data sets and forming different layers, much like you did in steps 3-6. 
Click on the “Add” button next to layers and widgets. Then click on “Add an empty layer.” Click on this empty layer.
In the bottom right-hand corner of the screen, you should see little blue rectangles. The left rectangle has three boxes. The left box will create dots, the middle box will create lines, and the right box will create polygons. Click on the appropriate box.

You should now be able to click on the map to create the element you chose in the previous step. 
Note: a point can be moved to change its placement. For lines and polygons, the points can also be moved to change their placement/shape. To do so merely click and drag the appropriate point. 
Note for lines and polygons: the first click on the map will appear as a dot. To create the line/polygon continue to click at other places on the map. 
If applicable write in the “description” and “name.” Click “Add.” 
If you have already clicked “Add” but still need to edit the point, line, or polygon, then click on it and a box with a pencil graphic should appear. Click on this box and you should be able to edit the point, line, or polygon. 

You can continue to create dots/lines/polygons by following steps c-e. 
Note: Once you have created a layer with a dot, line, or polygon, you will only be able to make more of the same element for that layer. Thus, a layer will be only points or lines or polygons, not any combination of the three.

Adding pop-ups:
Pop-ups are windows that show information entered in your data sheet. They look something like:
	
Click on the layer that you want to add pop-ups to. You should now have these tabs to choose from:

Click on the “Pop-up” tab. The layer automatically has “None,” but you can choose from “Light,” “Dark,” “Color,” and “Image.”
Under “Show items” click the column(s) you want to use. The window will display the information from that column and specific to that point.
You can change the size of the window and if using the “Color” popup you can change the color of the header
You can decide whether you want the information window to appear by hovering the cursor or by clicking with the cursor:

Note: You can have different information for both hovering and clicking. Just make sure you click different columns

Creating links in your popups:
To add links to your map, you will need to create another spreadsheet or edit a previous spreadsheet.
Choose one column that will have your links. Enter the following text to link from your map to another site: <a href=“http://url.com”>link<a/>. The text in quotes will link to the site http://url.com and link will be the text that appears on the screen. Your popup will look similar to: 

Type the appropriate urls and text for each point in your column. Make sure you also have the latitude and longitude columns. 
Upload the spreadsheet to Carto. 
Create popups, see step 9 above. You should now have popups with links to another site. Click on the links in your map to make sure they work.

Create more layers by adding another group of entries and further adjust your process until you're confident that you're ready to go.
You can repeat steps 2-8 to add another layer with more points to your map. 
You can create a layer with census data. See step 11 below. 
Please note that when adding multiple layers to the map, the order they are listed will determine which layers are above other layers. The data set at the top of the list will appear as the topmost level of the map. 
To rearrange the order, hover the cursor to the left of the data set and click on the rectangle of dots. Then drag the data set above or below the others. 

In the example above, “untitled_table_5” will appear on top of “lost_in_the_city_geo…” in the map.

You can add a map layer that is made up of census data. It’s simplest to use data in a form that Carto supports, like shapefiles. Here, we will show how to use data from  http://opendata.dc.gov/ (which is specific to D.C.) 
To use http://opendata.dc.gov/:
If you have something specific in mind, you can use the search bar on the homepage.
 Or you can scroll down the homepage until you see “Browse Data by Theme.” Probably “Demographics” is useful, but you might want to look at other categories too. 
Once you have found a good data set download it as either a KML file or a shapefile. 
To add the data to your map click “Add.” 

If you have already uploaded the dataset, then click on it and click “Add layer.” If you still need to upload the dataset, then click on the tab “Connect Dataset” and drop your file here and then click “Add layer.”
Once you have uploaded the data to Carto you can style the map layer. For example, once you have made one of the columns a widget you can autostyle it, by clicking the raindrop icon:








