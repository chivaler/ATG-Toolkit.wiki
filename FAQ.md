### I found a bug/defect
* Please raise an issue on [Issues Tracker](https://github.com/chivaler/ATG-Toolkit/issues) with detailed steps of reproduce. Priority will be chosen depending on its severity and estimated scope.

### I found OOTB XMLs/DSP tags(with bean name), which navigation wasn't implemented yet.
* Please raise an issue on [Issues Tracker](https://github.com/chivaler/ATG-Toolkit/issues) with list of tags and file example which should be covered additionally. Suppose such extension could be delivered fast.

### GoToComponent Action isn't available, or I don't see any activity when pressing Alt+P
* Ensure that file is located under proper configuration root, or configuration layer root

### Classes/configs of project's modules appeared as libraries after attaching Atg Libraries
* These modules have wrongly set or empty property "ATG Module Name". So parser wasn't able determine that this libraries aren't OOTB, and already present in the project as sources. See [[Dependency-management|Dependency-management]] for details

### I want to remove everything related to this plugin
* Go to *File | Project Structure | Facets | ATG Facet* and select all and remove them. After this plugin could be removed/disabled with no effects. Otherwise if facets removal was skipped, IDEA will notify about not-supported facets and propose to remove them

### I don't want to setup Facets. Is there a easier solution?
* Version 0.5 doesn't use Facet functionality, but has less functionality. It could be used with disabled plugin update

### I have small ATG pet/mentoring project. How to try functionality, provided by plugin?
* Install plugin named *ATG Toolkit* from plugin install page *File | Settings | Plugins | Browse Repositories*
* In case if Framework Detector find folder with your configuration files you'll be asked to accept creation of facet configuration with configuration root set
* Otherwise, or additionally, you should manually right-click on root folder of your configuration files and click *MarkAs ATG Config Root*
* Ensure, that you already have MANIFEST.MF file in the proper folder under $ATG_HOME, or create this file. *ATG-Required* header should be properly configured to contain those modules, which (or which parents') classes you want to use in your project
* Ensure that you have properly configured ATG_HOME environment variable. Otherwise you could manually set IntelliJ *Path Variable* ATG_HOME to proper location
* Go to *File | Settings | Languages & Frameworks | ATG Toolkit* and check both *"Attach Configurations..."* and *"Attach ClassPaths..."*. Press OK