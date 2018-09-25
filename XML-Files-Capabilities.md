## Navigation capabilities (Ctrl+click)
### PatchBay XMLs
* Nucleus-name attribute link to appropriate component
* Initial-context-factory link to appropriate component
* Destination-name link to all places where this destination is uses. So you are able to identify all consumers/producers/filters for some destination
### Pipeline XMLs
* Dependencies link 
* Same for Maps and ServiceMaps
* Resolving setter links to 
* Xml files link to all suitable xml files
* Links to processor components
* Links to pipelinelinks (attributes: link, headlink, name). All layers of this XML are considered, so you are able to look on pipelinelink definition you replacing, or navigate to link defined in another file 
### Repository definition XMLs
* Value of "property-type" attribute if present link to the java class
* Injections of component to item-descriptor (attribute|value) link to all properties files of dependency component
* "super-type" links to the parent item-descriptor
* Attributes of item-descriptor (attribute|name) link to field of the class of item-descriptor