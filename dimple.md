This is the root object, it has no constructor, it's methods are static helper methods which might assist in extending the base functionality of dimple.  They are all independent of each other.

##### [Static Methods](#section-static-methods) #####

- [dimple.filterData(data, field, filterValues)](#filterData)
- [dimple.getUniqueValues(data, fields)](#getUniqueValues)
- [dimple.newSvg(parentSelector, width, height)](#newSvg)

<a name="section-static-methods"></a> 
### Static Methods ###

<a name="filterData"></a>**dimple.filterData(data, field, filterValues)** [ [code]](/PMSI-AlignAlytics/dimple/blob/master/src/methods/filterData.js) - Filter a passed data set.  This is a very limited method which simply filters a JSON dataset for some specific values.  We are in two minds as to whether this should be in dimple but it can be quite helpful for quick operations.  dimple is not primarily about data manipulation and if you wish to do anything complex we highly recommend using [miso](https://github.com/misoproject/dataset).

- *data (Required)*: A JSON Dataset to be filtered.

- *field (Required)*: A field from the dataset to by which to filter.  Only 1 field can be filtered by this method however the fields can be chained to filter by multiple values.  As mentioned above, if you are doing data manipulation please try out [miso](https://github.com/misoproject/dataset).

- *filterValues (Required)*: One or more values by which to filter the dataset.  Only rows whose values in the field column match one of the filter values passed will be returned.  This can be either a single value or an array of values.


	- Array of field values- e.g. `dimple.filterData(myData, Brand, ["Coolio", "Uncoolio"]);` only rows where the brand is either 'Coolio' or 'Uncoolio' will be returned.
	
	- Single field value - e.g. `dimple.filterData(myData, Brand, "Coolio");` only rows where the brand is 'Coolio' will be returned.

- *returns (JSON data)*: A subset of the passed data filtered as described above.

Example:

    // Make a simple dataset
	var myData =  [
		{ "Brand":"Coolio", "Region":"Hipsville", "Sales Volume":1000 },
		{ "Brand":"Uncoolio", "Region":"Hipsville", "Sales Volume":500 },
		{ "Brand":"Coolio", "Region":"Dullsville", "Sales Volume":100 },
		{ "Brand":"Uncoolio", "Region":"Dullsville", "Sales Volume":2000 }
		{ "Brand":"Coolio", "Region":"Nowhere", "Sales Volume":1500 },
		{ "Brand":"Uncoolio", "Region":"Nowhere", "Sales Volume":200 }
	];
	var hipOrDullData = dimple.filterData(myData, "Region", ["Hipsville", "Dullsville"]); // Rows 1, 2, 3 and 4
	var coolData = dimple.filterData(myData, "Brand", "Coolio"); // Rows 1, 3, 5
	var coolAndHipData = dimple.filterData(dimple.filterData(myData, "Brand", "Coolio"), "Region", "Hipsville"); // Row 1 only


<a name="getUniqueValues"></a>**dimple.getUniqueValues(data, fields)** [ [code]](/PMSI-AlignAlytics/dimple/blob/master/src/methods/getUniqueValues.js) - Return a grouped dataset of just unique values for the passed fields.  As with [filterData](#filterData) this has a questionable place in dimple but can be useful for certain operations and is required internally for dimple so may as well be exposed.  dimple is not primarily about data manipulation and if you wish to do anything complex we highly recommend using [miso](https://github.com/misoproject/dataset).

- *data (Required)*: A JSON Dataset to be filtered.

- *fields (Required)*: The fields whose unique combination of values should be returned

	- Array of field names - e.g. `dimple.getUniqueValues(myData, ["Brand", "Region"]);` an array will be returned with all unique combinations of brand and region e.g. "Coolio/Hipsville".
	
	- Single field name - e.g. `dimple.getUniqueValues(myData, "Brand");` a dataset will be returned with just unique values for brand.

- *returns (string array)*: An array of distinct values for the combined fields.


Example:

    // Make a simple dataset
	var myData =  [
		{ "Brand":"Coolio", "Region":"Hipsville", "Sales Volume":1000 },
		{ "Brand":"Uncoolio", "Region":"Hipsville", "Sales Volume":500 },
		{ "Brand":"Coolio", "Region":"Dullsville", "Sales Volume":100 },
		{ "Brand":"Uncoolio", "Region":"Dullsville", "Sales Volume":2000 }
		{ "Brand":"Coolio", "Region":"Nowhere", "Sales Volume":1500 },
		{ "Brand":"Uncoolio", "Region":"Nowhere", "Sales Volume":200 }
	];
    // An array of 2 values Coolio and Uncoolio.
    var brands = dimple.getUniqueValues(myData, "Brand"); 
    // Returns an array of all 6 brand/region combinations
    var brandRegions = dimple.getUniqueValues(myData, ["Brand", "Region"]); 

<a name="newSvg"></a>**dimple.newSvg(parentSelector, width, height)** [ [code]](/PMSI-AlignAlytics/dimple/blob/master/src/methods/newSvg.js) - Simply adds an svg element based on the passed selector and returns the underlying svg element.  Those familiar with d3 might be happier writing the d3 code directly which isn't much more complex.  This method is only included to aid those who struggle with d3 chaining.

- *parentSelector (Required)*: A selector string for an element in the DOM such as `#myDiv` to select by ID or `body` to place the svg in the body of the document.

- *width (Required)*: The width of the svg.  This can be set with any suitable html size string, an integer will cause absolute positioning in pixels.  E.g. `"50%"` will set the SVG to be 50% of the parent containers width while "100px" will always be 100 pixels regardless of the parent size.

- *height (Required)*: The height of the svg.  This can be set with any suitable html size string, an integer will cause absolute positioning in pixels.  E.g. `"50%"` will set the SVG to be 50% of the parent containers height while "100px" will always be 100 pixels regardless of the parent size.

- *returns ([SVG](/mbostock/d3/wiki/SVG))*: The newly added svg object.

Example using dimple:

	// Add an 800 x 600 pixel svg area to the body of the document
	var svg = dimple.newSvg("body", 800, 600);

Example using d3:

	// Add an 800 x 600 pixel svg area to the body of the document
	var svg = d3.select("body")
		.append("svg")
			.attr("width", 800)
			.attr("height", 600);