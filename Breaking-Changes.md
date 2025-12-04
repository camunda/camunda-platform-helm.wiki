# WIP
The concept of a “Breaking change” is dependent on the idea of a “stable api”. In typical HTTP REST API development, the stable api represents the format of the json inputs producing the same outputs, and a breaking change would be anything that requires the inputs to change. In the helm chart, the stable api is represented by the values.yaml input for structured fields, and the output is the rendered kubernetes manifests.

Examples:
A new values.yaml option is added that is optional to define => feature
An already released helm chart values.yaml option is removed => Breaking change
Users needing to set a new environment variable as a mitigation for a bug => bug

There is some nuance when dealing with unstructured fields like `<component>.env`. Overriding environment variables comes with risk that something will break during a patch release. This is unavoidable simply because we cannot account for every possible option being overridden. In the concept of a stable api, consider what the functionality of the key is. The env key allows for setting extra environment variables for overrides. If a new helm bugfix breaks a currently-used mitigation or makes that mitigation obsolete, it’s still possible to override environment variables, even if the functionality within the app may error out as a result (which would be a bug, not a breaking change). 
