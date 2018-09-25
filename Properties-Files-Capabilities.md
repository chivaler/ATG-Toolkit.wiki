## Navigation capabilities (Ctrl+click)
* Dependencies link to all properties files of dependency component
* Same for Maps and ServiceMaps
* Resolving setter links to 
* Xml files link to all suitable xml files
* Value of "$class=" property link to the java class
* Keys link to fields of the class (or its parent)

## AutoComplete capabilities (Ctrl+Space)
* Proposes to set *$class* property, if it's not set yet
* Proposes to set all fields which class have, which java class or its parents contain, excluding those parents which is set in property *Classes patterns which should be ignored when obtaining setters* of *File | Settings | Languages & Frameworks | ATG Toolkit*
* Proposes all components instantiated with given property class

## GoTo overrides/references of this component(Alt+P)
* Feature works, if files in located under configuration root, configuration layer root, or jar file to be able to determine component name
* In case in there is only one file in search result - IDEA will navigate to it without showing GoTo window
* In case if feature *Show overridden configuration files for the component in GoToComponents action* is enabled in *File | Settings | Languages & Frameworks | ATG Toolkit* - search will shows all properties of this component (OOTB configurations are also included if OOTB configurations are attached)
* In case if feature *Show references to the component in GoToComponents action* is enabled in *File | Settings | Languages & Frameworks | ATG Toolkit* - search will shows all components and JSPs where this component is injected in (OOTB configurations are also included if OOTB configurations are attached).
Note. due to limitations of IDEA Community links couldn't point on some element on jsp page, so reference in jsp references only to jsp, but not a place in jsp

## Refactoring
### Property rename
* When field in some class is being renamed - it replaces also in all properties for components instantiated from this class or its inheritors, where this field is set
### Properties file rename
* When some property file is renamed, all places, where this component is injected change also
### Properties file move to another directory
* When file is moved to another directory, all places, where this component is injected change also
