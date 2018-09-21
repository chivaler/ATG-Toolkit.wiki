Plugins gives capability to attach OOTB configuration files.
These files will be shown in links resolving

How it works:
1. Takes atgModuleName form module facet. 
1. Parses MANIFEST.MF file for this module in ATG_HOME folder.
1. Takes list of required modules from manifest. 
1. Skips fro this list those which are present in the project(searches by atgModuleName in all Atg facets in the project)
1. Remaining modules treats as OOTB modules. Parses their MANIFEST files. 
1. Attaches  all their configRoots or/and classRoots (depending on which options are enabled) as libraries

PS When resolving link for the component/element - its looked in all configuration roots, namely all config.jar attached as libraries, and manually chosen configuration roots for all modules in disregard of either this file is in dependent module or not.