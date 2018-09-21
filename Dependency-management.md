Plugins gives capability to attach OOTB configuration files.
These files will be shown in links resolving
Scope is ignored.

How it works:
1. Takes atgModuleName form module facet. 
2. Parses MANIFEST.MF file for this module in ATG_HOME folder.
3. Takes list of required modules from manifest. 
4. Skips fro this list those which are present in the project(searches by atgModuleName in all Atg facets in the project)
5. Remaining modules treats as OOTB modules. Parses their MANIFEST files. 
6. Attaches as libraries all their configRoots or/and classRoots (depending on which options are enabled)