Facets in Jetbrains SDK are functionality, which allows to configure and store additional data for modules.
ATG-Toolkit plugin provides ability to work with **ATG Facet**. It is used to hold ATG-related properties, namely:
* Correspondence of project's module and ATG module. Property *Atg Module Name* is used for this purpose. If your resulting module is located in *$ATG_HOME/ParentModule/MyModule* you should use *ParentModule.MyModule* as its name
* List of configuration roots inside module sources
* List of configuration layer roots inside module sources and their layer names (Only basic functionality is provided now)
* List of j2ee/web roots inside module sources

Property *Atg Module Name* could be blank as example when this module is actually holder of some localconfigs or layers, and have no corresponding module inside *$ATG_HOME*

*Be aware that modification of roots (addition or removal) doesn't work from the facet page. You should use MarkAs actions for this purpose*

[[images/facetSettings.png|facetSettings]]