## GoTo ATG Components (Alt+P)
* Seeks for all components, which instantiated from this class ($basedOn is taken into consideration) and their overrides
* Class should be public and not abstract

## Create ATG Component (additional action under components in GoTo window Alt+P)
* Action "Create ATG Component" creates property file in the default location. First configRoot of the module is taken, and component name is used the same as canonical name of the class
* Ex. for the myparentpackage.mypackage.MyClass next file will be created .../myparentpackage/mypackage/myClass.properties
* Also it iterates over all fields, and tries to inject unambiguous components. 
* Ex. you have in your project only one component /atg/dynamo/transaction/TransactionManager for the class atg.dtm.TransactionManagerImplfor. So if you have TransactionManager myTransactionManager field in your class, myTransactionManager=/atg/dynamo/transaction/TransactionManagerwill be put into newly created properties files. Otherwise, if several components are applicable - empty value is myTransactionManager=
* In case if file already exists - opens it