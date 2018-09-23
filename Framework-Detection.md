Plugin gives capability of detection when ATG components are present in you project
This feature simplifies basic ATG configuration for project, disregard of either this project is large or small.
Detector searches for *property* files which starts with *$class=* property
When suitable file is found, detector determines which parent folder of this files is actually root based on
patterns, configured in plugin settings page *File | Settings | Languages & Frameworks | ATG Toolkit*, namely:
* ATG Configuration root patterns
* ATG Configuration layer root patterns

In case, if detector finds needed property files and succeeded to determine their roots, it asks for user confirmation of attaching these roots.
[[images/frameworkDetected.png|frameworkDetected.png]]
[[images/frameworkDetected.png|frameworkSetup.png]]

After user's confirmation *ATG Facet*s will be created with configured configRoots/configLayerRoots for all modules where detector found such roots
Besides when the create facet, detector seeks for the J2EE/Web roots inside module root. 
If it finds /WEB-INF/web.xml file under any folder of the module(considered as ATG module), this folder is treated as J2EE root, and is added to the appropriate property of *ATG Facet*

### Notes
* Local installation of ATG isn't required for this feature
* IDEA performs detection on project's opening or import/addition of modules
* Detection could be disabled on *Project Settings | Facets | Detection* page
* Detection is performed only for modules which has no configured *ATG Facet* yet 
* Patterns should suit folder naming of present project
* If there is a root for configuration files which doesn't match any pattern - detector skips this folder
* If there is some configuration folder or configuration layer folder which doesn't contain any property file which declares a component, or overrides its class, basically - doesn't contain $class property - detector skips this folder
* Detector couldn't determine correspondence of your module to target module under *ATG_HOME*. *ATG Module Name* property should be set manually 
* Detector couldn't determine layer name for configLayer root

Due to limitations of the SDK detector couldn't detect roots only by names, or roots with no files inside. Only files with unique framework data could trigger framework detection
And seems like framework setup page could not be extended to show more informative results, like which roots were found