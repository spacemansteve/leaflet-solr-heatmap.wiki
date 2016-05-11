Heatmap/UI Configuration Documentation

**Solr URL:** The full url of your Solr instance, including the core name.  It must be accessible via JSONP.  The Solr instance may be running on your local host.  For example, you can use something like http://localhost:8983/solr/jstorTest.  What if a Solr instance isn’t publically accessible?  This site, like Banana dashboards, assumes Solr is visible.  If it isn’t, perhaps you can set up a tunnel that goes through your localhost and provide that url.  

**Render Style:** Heatmaps can be rendered in three distinct styles: cluster groups, rectangles and bubbles.  
The bubble display creates a L.heatlayer to render colorful bubbles.  On map click events, it can display nearby documents in a popup.  This requires providing several other parameters.
The rectangle renderer draws each Solr heatmap cell as a colored rectangle.  Clicking on a cell shows the number of documents it represents.
Cluster rendering uses L.MarkerClusterGroup.  Clicking on an icon zoom in, essentially showing what the icon represents.  The counts on the icon make sense if your spatial data only contains points.  If your spatial data includes bounding boxes, each Solr document can be under multiple documents so it appears in the counts for multiple icons.

**Color Map:** A comma separated list of colors to use to render the Solr results.  Colors can be hex rgb values or color names.  Values for alpha/transparency can not be provided.  Before a color is applied to the Solr document counts, we first apply a Jenks classifier algorithm to place the counts into groups.  Each group is assigned a separate color.  The number of Jenks groups requested is based on the number of colors in the provided colormap.  If there is insufficient variation in the Solr counts, the number of groups created by the Jenks algorithm is reduced.  There’s currently a problem with the color display when the render style is set to heatmap, the cells come out too hot.  This is an issue in the underlying leaflet library.  

**RPT Field:** Solr can compute a heatmap spatial facet on fields of type RPT.  Solr returns the facet a as two dimensional array of document counts.  Each document’s RPT spatial extent can be represented by a point, a bounding box or a polygon.

The following fields only apply when using the heatmap render type.

**Nearby Field:** When the user clicks on the map the library can display a list of nearby items.  These nearby items are computed using a Solr query.  If your Solr index only holds point data, you can re-use your RPT field and the library sends a spatial Solr query based on geodist and geofilt.  If your Solr index includes spatial data represented as bounding boxes or polygons, this distance based query is not appropriate because the distance from a mouse click to a bounding box is not well defined.  In this case, the library sends a spatial query based on intersection with the map.  UPDATE: This is true for Solr 5.3.  Solr 5.5 might compute distance to a bounding box, further investigation is required.  

**Nearby Field Type:** either BBox or RPT.  See the Nearby Field description for details.

**Popup Fields:** If you want map clicks ignored, do not set this field.  Otherwise, this field can hold  a couple different kinds of values.  If it is a comma separated list, then it represents the Solr field names to display for each document.  Each element in this list can be a string representing the field name or a two element array.  If an array, the first element is the field name while the second argument is a JavaScript function that is the custom field formatter for this field.  The value for the popup fields can also just be a JavaScript function.  In this case, the function is passed each Solr document to format.  It should return an HTML string to display.

A custom field formatter is useful if, for example, you want field formatted to include a link to some resource.  Let’s say my Solr index includes a document object identifier (doi) field and from this identifier I can easily compute a link to the resource.  To display this field as an HTML link, I first need to create a JavaScript function to compute the link.  In my case:

doiLinker = function(doc)
    {
           var value = doc['doi'];
           if (Array.isArray(value))
               value = value.join();
        var returnValue ="<a target='_blank' href='http://www.jstor.org/stable/" + value + "'>" + value + "</a>.  ";
           return returnValue;
}

Custom field formatter functions are passed the entire Solr document as a JSON object.  First the example code gets the value of the doi field.  Note that this field may have been stored as a multi-value field in Solr.  If so, we eliminate the array and collapse all values in the array into a string.  Then we generate an html anchor tag.  In this case, the link is simply a string constant with the doi concatenated on the end.
We specify custom field formatters in the list of fields to include popup.  For example, if we want the popup to include just the title and the doi field we would specify

var popupFields = [‘title’, [‘doi’, function(doc){return doiLinker(doc);}];

The popupFields variable is passed to the L.solrHeatmap in the options argument along with the rest of your configuration parameters.

What if you wanted to display the title field as a link that included the doi?  Since the custom field formatter is passed the entire Solr record, the title field’s custom field formatter could access the doi field value to create a link for the title.  What if the custom field formatter isn’t flexible enough?  You can set popupDisplay to a function.  The function takes three arguments: the entire Solr response, the location of the click and the solr heatmap layer object.  This function can display the results in another div, use a jQuery popup window, etc.


**Popup Sort Fields:** If nearby items are being displayed in a popup, in what order should they be displayed?  If this field is set, items are sorted by it in descending order.  If this field isn’t set, a default scoring is applied in the Solr query.  If the nearby field type is RPT, closest items are listed first.  If the nearby field type type is BBox, documents with the largest intersection to the map are listed first.  


Other parameters not configurable via the example UI

**maxSampleSize:** The Jenks classifier is the slowest step in rendering Solr results.  Rather than running it on the all the Solr results, it can optionally run on just a subset.  Typically this doesn’t affect the results very much.  The value of maxSampleSize is the maximum number of Solr results to pass to Jenks.  It defaults to running the classifier on all Solr results.  Typically, I set it to 400.  If, for example, Solr return 800 document counts and maxSampleSize was set to 400 then every other Solr count would be passed to Jenks.  Using 400 tends to quickly provide very usable results.

**solrErrorHandler, solrSuccessHandler, solrNearbyErrorHandler, solrNearbySuccessHandler:**
These functions, if provided, are called while processing the Solr result.  The first two are called while processing standard Solr heatmap results.  The last two are called while processing Solr responses looking for nearby objects (after a mouse click).  

**renderCompleteHandler:** Called after processing of Solr heatmap results is complete.

**popupHighlight:** A boolean, when true mouseover highlighting is added to items in the popup list of nearby items.  This includes setting the background color of the item and drawing its bounding box on the map.

**showGlobalResults** put a popup in the lower left corner results from the entire map.  This variable may be renamed, Global probably shouldn't be in it.
