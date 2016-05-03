
leaflet-solr-heatmap is a JavaScript library that defines a Leaflet layer.  The repository includes an Angular 1.5 component wrapper for the library.  This should make it easy to use in an Angular 1.5 application.  

The file [leafletSolrAngularComponent.js](https://github.com/spacemansteve/leaflet-solr-heatmap/blob/master/leafletSolrAngularComponent.js) includes the code needed to easily create an Angular 1.5 component.  Specifically, the variable leafletSolrComponentOptions defines the bindings, template and controller for a leaflet-solr-heatmap component.  Code in this file does not actually create the component, that is left to be done in the call to angular.model, for example:

    angular.module("myapp",[])
    .component('leafletSolrComponent',leafletSolrComponentOptions)            
    ...

Once the leafletSolrComponent has been defined, a leaflet map with the heatmap layer can be added to the web page.  This is done by declaring a tag name leaflet-solr-component.  This can can include attributes to configure the map and layer.  For example:

    <leaflet-solr-component the-title='theTitle' mapdivid='map' solr-url='http://localhost:8983/solr/jstorTest'
       options='{"field": "bbox_srpt", "nearbyField": "bbox_bbox", "popupDisplay": ["doi","title"],"type": heatmap"}'>               
    </leaflet-solr-component>

Note that the "options" attribute contains a hashtable which holds many values.  



