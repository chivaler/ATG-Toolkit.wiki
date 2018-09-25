On of the features of *Apache Buildr* tool is capability of creating IDEA files (iml, ipr) based on buildfile configuration, namely *idea* task.
If *Apache Buildr* tool is used as build tool for the ATG-related project, it could be extended to create *ATG Facet* for all modules which are ATG modules. 
In such case developers could not spend time for manual choosing of the ATG-related source roots. 

Please consider the template below to create suitable script for the project with proper relative paths and variables. 
Such script should be included before evaluation of project's buildfile

```ruby
after_define do |project|
  ...
  project.iml.add_component("FacetManager") do |component|
    component.facet :type => 'AtgModuleConfiguration', :name => 'ATG Facet' do |facet|
      facet.configuration do |conf|
        ...
        unless base_atg_folder.nil? || atg_folder.nil?
          atg_module_name = base_atg_folder +"." + atg_folder
          conf.atgModule :name => atg_module_name unless project.link.manifest_data_definition.nil?
        end
        
        if File.directory? project._('src', 'main', 'config')
          conf.configRoots do |configRoot|
            configRoot.root :url => "file://$MODULE_DIR$/src/main/config"
          end
        end
  
        unless j2ee_modules.empty?
          conf.webRoots do |configRoot|
            j2ee_modules.each do |key|
              configRoot.root :url => "file://$MODULE_DIR$/src/" + key
            end
          end
        end
  
        unless config_layers_map.empty?
          conf.configRoots do |configRoot|
            config_layers_map.each do |key, value|
              configRoot.root :url => "file://$MODULE_DIR$/" + value,
                              :layerName => key
            end
          end
        end
      end
    end
  end
  ...
end
```


