### I found a bug/defect
* Please raise an issue on [Issues Tracker](https://github.com/chivaler/ATG-Toolkit/issues) with detailed steps of reproduce. Priority will be chosen depending on its severity and estimated scope.

### I found OOTB XMLs/DSP tags(with bean name), which navigation wasn't implemented yet.
* Please raise an issue on [Issues Tracker](https://github.com/chivaler/ATG-Toolkit/issues) with list of tags and file example which should be covered additionally. Suppose such extension could be delivered fast.

### GoToComponent Action isn't available, or I don't see any activity when pressing Alt+P
* Ensure that file is located under proper configuration root, or configuration layer root

### Classes/configs of project's modules appeared as libraries after attaching Atg Libraries
* These modules have wrongly set or empty property "ATG Module Name". So parser wasn't able determine that this libraries aren't OOTB, and already present in the project as sources. See [[Dependency-management|Dependency-management]] for details

