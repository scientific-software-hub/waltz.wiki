# Developer Guide

## Implementing new widget

step by step + explanation
...

## PlatformContext 

...

## UserContext

UserContext contains data relevant to a user of TangoWebapp. As for v0.3 UserContext contains the following information:

 - user name
 - rest url -- REST API entry point URL aka _http://localhost:10001_
 - tango hosts -- a number of tango hosts entered by the user via tango hosts widget
 - device filters -- a number of device filters entered by the user via device filters widget

### Customizing

...

### External storage

By default TangoWebapp comes with an embedded in-memory server side storage for the UserContext. This means that all the data will be lost if app is restarted. However it is very easy to implement a permanent storage.

Such storage can be a dedicated service that follows very simple API:

`GET url?id=user_name` returns base64 encoded stringified JSON UserContext instance

`POST url?id=user_name&data=data`, where _data_ is a base64 encoded stringified JSON value of the UserContext instance to overwrite the stored data or null to delete the data 




## Platform API

...

models

controllers

views

# How to resolve webix in IDEA

1. Go to index.html and download webix library:

![Download webix](images/download-webix.png)

2. Once downloaded go to project structure (_File_->_Project Structure_); choose _Global Libraries_ and attach webix_debug to a module with your application:

![Attach webix](images/attach-webix.png)

 

# How to add new webix component

1. create new file in `resources/tango_webapp` e.g. `resources/tango_webapp/device_tree.js`
2. add newly created file to `resources/tango_webapp/setup.js`:

```javascript
MVC.Object.extend(TangoWebapp.ui, {
    _webix_files: [
        "dashboard",
        "devices_tree" //<--------
    ]
});

//... 
```

3. start prototyping your component:

```javascript
/** @module DevicesTree*/
(function(){
    //it is better to assign protoUI to a variable to ease navigation in project structure tab, see below
    /**
     * @type {webix.protoUI}
     */
    var devices_tree = webix.protoUI({...})

})();
```

With protoUIs assigned to variables _Structure_ tab gives an easy way to navigate between protoUIs:

![Structure](images/structure-tab.png)

# How to properly initialize a new component

1. Create application's ui after platform_context.create i.e. in application's main controller do:

```javascript
//controllers/tango_webapp/main_controller.js
"tango_webapp.initialize subscribe": function (event) {
  // event.data contains fully properly initialized PlatformContext model
  var platform_context = event.data;
  webix.ui({
     view: 'devices_tree', // custom webix component created above
     context: platform_context
  } ,0, 'content')
}
```

2. In your component define __ui_ and _$init_ functions:

```javascript
//resources/tango_webapp/devices_tree.js


/**
 * This function returns ui definition for this component. It can be of any complexity
 * 
 * @private
 */
_ui:function(){
  return {
    template: 'ui'
  };
},
/**
 * @param {Object} config a configuration object passed to webix.ui function call
 */
$init: function(config){
    webix.extend(config, this._ui());//attach our custom UI to this component

    //config.context is a platform_context passed from main_controller, see above
}
```

# How to handle OpenAjax events

1. Extend your webix component with _TangoWebapp.mixin.OpenAjaxListener_

```javascript
var my_component = webix.protoUI({
  ...
}, TangoWebapp.mixin.OpenAjaxListener,webix.ui.view)
```

2. Define handlers:

```javascript
var my_component = webix.protoUI({
  do:function(){ 
    console.log("my_compnent does this!");
  },
  defaults: {
    on: {
      "tangowebapp.user_context.init subscribe":function(event){
          var self = event.controller;// obtain a reference to this object i.e. this component
          self.do();
      }
    }
  }
}, TangoWebapp.mixin.OpenAjaxListener,webix.ui.view)
```

Full list of events will be published in the documentation soon.

# How to do test driven development

JavaScriptMVC provides testing facility. Tests can be unit or functional.

## Functional

1. Create functional test using command line tool:

`$/tango_webapp> ./jmvcc jmvc/generate/test functional devices_tree`

This creates file in `test/functional`. Move it into `tango_webapp` if required.

2. Add newly created test:

```javascript
//apps/tango_webapp/test.js

include.functional_test(
  "tango_webapp/devices_tree"
);
```

3. Now add some tests:

```javascript
//test/functional/tango_webapp/devices_tree_test.js
new Test.Functional('devices_tree_test', {
    test_open: function () {
        webix.ui({
            view: 'window',
            id: 'devices-tree-test-window',
            body: {
                view: 'devices_tree',
                id: 'devices-tree-test',
                //PlatformContext is created automatically during tests setup
                //see test/setup.js
                context: PlatformContext  
            }
        }).show();

        this.assert($$('devices-tree-test').isVisible());
    },
    //Do some tests
    test_close: function () {
        $$('devices-tree-test-window').destructor();
        this.assert_not($$('device-panel-test'));
    }
```

4. Reload application. Make sure your are running it in test mode:

```//html
//index.html
<script type="text/javascript" src="jmvc/include.js?tango_webapp,test"></script>
                                                                 ^------------//
```

# How to test app in production mode

1. Build the app, from the project root execute gradle command:

```console
$> gradle prepareWar
```

The _good_ output is:

```console
...
<<<<<< Compiler output end.
Compressed to 'apps/tango_webapp/production.js'.
Executing compiler with arguments: [--js, resources/tango_webapp/logger_view.js, --js, resources/tango_webapp/dashboard.js, --js, resources/tango_webapp/devices_tree.js, --js, resources/tango_webapp/spectrum_plot.js, --js, resources/tango_webapp/image_plot.js, --js, resources/tango_webapp/test_device_panel.js, --js, resources/tango_webapp/device_view.js, --js, resources/tango_webapp/device_properties_view.js, --js, resources/tango_webapp/device_polling_view.js, --js, resources/tango_webapp/device_events_view.js, --js, resources/tango_webapp/device_attributes_config_view.js, --js, resources/tango_webapp/device_logging_view.js, --js, resources/tango_webapp/device_monitor_view.js, --js_output_file, apps/tango_webapp/webix.js]
Compressed to 'apps/tango_webapp/webix.js'.
:prepareWar

BUILD SUCCESSFUL

Total time: 11.414 secs
$>
```

2. Define a new artifact in _File_->_Project Structure_:

![artifact](images/artifact.png)

Add a new artifact (Web application exploded) (1); Name it (2) and add _build_ (created by gradle command) as a directory content (3)

3. _Run_->_Edit configurations_->_Tomcat_ switch to deployment tab and add newly created artifact, specify context:

![deployment](images/deployment.png)

4. Run or restart Tomcat popup your browser and point it to _localhost:8080/TangoWebappProduction_. You are now see the app in production mode.