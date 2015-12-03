# Application Structure

This page will outline the structure that this tool intends to advocate.

Please note that your project structure may not have the same files depending on your choice to include jQuery/Bootstrap.

```
Project Root
|   .editorconfig
|   .gitignore
|   .jshintrc
|   bootstrap-sass.config.js              --> Configure Bootstrap to include/exclude components/styles
|   bootstrap-sass.config.scss
|   bower.json                            --> Bower package config
|   package.json                          --> Node package config
|   webpack.config.js                     --> WebPack config
|   webpack.production.config.js          --> WebPack production config
|   
+---bower_components                      --> Contains installed bower components
+---build                                 --> Output folder for build process
+---node_modules                          --> Contains installed node modules
\---src                                   --> Source folder, this is where we do our work
    |   index.html                        --> Index HTML file that is loaded first by the browser
    |   index.js                          --> Index.js entry point for our application, contains all routes
    |   
    +---components
    |   |   README.md
    |   |   
    |   \---myComponent                   --> Example component structure
    |           controller.js             --> Controller for this component if needed
    |           index.js                  --> Wrapper for our component to make importing easier. No need to edit.
    |           style.scss                --> Component specific styles
    |           view.js                   --> Mithril view for this component
    |           viewModel.js              --> View model for this component if needed
    |
    +---layouts
    |   |   README.md
    |   |   
    |   \---myLayout                      --> Example layout structure
    |           controller.js             --> Controller for this layout if needed
    |           index.js                  --> Wrapper for our layout to make importing easier. No need to edit.
    |           style.scss                --> Layout specific styles
    |           view.js                   --> Mithril view for this layout
    |           viewModel.js              --> View model for this layout if needed
    |           
    +---images                            --> Project images
    |       README.md
    |       
    +---models                            --> Contains all the models for this project
    |       myModel.js                    --> Example model file
    |       README.md
    |       
    +---modules                                 
    |   |   README.md
    |   |   
    |   \---myModule                      --> Example module structure
    |           controller.js             --> Controller for this module
    |           index.js                  --> Wrapper for our module to make importing easier. No need to edit.
    |           style.scss                --> Module specific styles
    |           view.js                   --> Mithril view for this module
    |           viewModel.js              --> View model for this module if needed
    |           
    \---style
            index.scss                    --> Entry point for our SASS, contains all imports
            _bootstrap-customizations.scss
            _pre-bootstrap-customizations.scss
```