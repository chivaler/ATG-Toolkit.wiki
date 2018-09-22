Plugins gives capability to attach Out-Of-The-Box(OOTB) components configurations and OOTB classes to your modules.
These files will be shown when resolving links.
It's helpful when you want to inject some OOTB components, or want to look original version of pipelinelink/component  etc which you extend/override.

### Prerequisites:
1. Environment variable "ATG_HOME" should be correctly configured in system or ""
1. All modules of the project, which actually builds to ATG modules inside ATG_HOME folder should have configured ATG Facet
1. All these modules should already have *MANIFEST.MF* in appropriate folder inside *ATG_HOME*

### How it works:
1. Takes all modules, which has configured *ATG facet* and particularly *ATG Module Name*
1. Depending on the **ATG Module Name** from these modules facets, parses appropriate **MANIFEST.MF** file for this module in *ATG_HOME* folder.
1. Takes list of required modules from manifest (*ATG-Required* header) 
1. Removes from this list those which are present in the project(searches by *ATG Module Name* in all ATG facets in the project)
1. Remaining modules are treated as OOTB modules. Parses their MANIFEST files. 
1. Attaches all their (and their dependencies) configRoots or/and classRoots (depending on which options are enabled) as libraries
### Notes
1. In case if you have some configured dependency management (Buildr/Maven/Gradle etc), which attaches OOTB classes to the project you shouldn't use
1. Only modules which are required for any module inside project are added as libraries 
1. If one of parent modules has wrong or empty *ATG Module Name* - his configurations and classes will be added same as OOTB
1. If no OOTB modules are set as Required for any of project - no libraries will be added
1. All attaches by this plugin classes/configurations could be removed by turning off appropriate checkbox. These actions are revertable and don't change anything except libraries.
1. Only libraries which name starts with ATGConfig are used in components resolving. So, in case if you want to attach some jar from external module manually - append "ATGConfig:" to the name of the library
1. Unloaded modules of the project are ignored during processing

**PS** When resolving link for the component/element - search is performed in all configuration roots of project, namely all config.jar attached as libraries, and chosen configuration roots for all modules in disregard of either this file is in dependent module or not.

### Features to be done in future:
1. Decrease time needed for update all project to attach jar files.
1. Add Configurations for choosing, which sequence of modules will be used for running certain application. So resolving of components, classes skips those modules, which aren't related to application you are working now with.
1. Consider sequence of modules to know which its final component scope/class
1. Improve rendering of GoTo and reference resolving results to show in the table more valuable information, and remove useless one.