Welcome to the jaxb2-rich-contract-plugin wiki!

There is not much in here yet, but as the project grows and gets added more and more specialized functionality, the most basic concepts and intentions will be published here.

# News
* Version 1.17.0 has been released. It fixes an issue in the group-contract plugin. When adding more than one upstream module with an "episode", the group-contract plugin would only recognize a single one and thus miss some of the generated interfaces from the upstream module, leading to "no interface found for attribute group..." or " no interface found for model group ..." or "package ... not found" errors.

* Version 1.12.0 has been released. It includes a "visitor" pattern to traverse the property hierarchy of generated object graphs. Still needs some refinement, but it is already quite useful. Also an error introduced in 1.9.0 has been fixed which could lead to a fluent builder not taking on a value added with the "add..." methods.

* Version 1.5.2 has been released, for the first time to "The Central Repository". It now accepts command-line options to customize names of many generated source elements. In addition, handling of the infamous "CloneNotSupportedException" has been improved in the fluent-builder, copy, and clone plugins.
Due to the hosting requirements on Central, the groupId of the maven artifacts had to change. It is now: com.klemm-scs.util.

* Version 1.5.2 will allow you to customize names of some generated items in order to resolve naming conflicts. In 
addition, it will be the first version to be deployed to "The Central Repository".

* Version 1.5.1 has just been released. Besides a new "meta" plugin, there are a number of bug fixes and improvements!
