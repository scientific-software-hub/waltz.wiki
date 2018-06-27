Continuation for [Waltz workshop@SOLARIS](https://github.com/tango-controls/tango-webapp/wiki/TangoWebapp-Workshop@SOLARIS)

# IV. Developing custom application using Waltz (ex. TangoWebapp) platform


## 1. Implementing simple custom Dashboard

In this section we will first develop a new widget (Dashboard) and integrate it into Waltz. Next we will create a small custom application with this dashboard.

### Adding new widget

1. Create new _.js_ file in resources/webix_widgets and name it **my_dashboard.js**

2. Copy'n'Paste the following code into the newly created file:

```javascript
/**
 * @module MyDashboard
 */
(function(){
    //this function is private to this module
    var newPlotWidget=function(){
        return {
            gravity: 3,
            template: "template"
        }
    };

    /**
     * @type {webix.protoUI}
     */
    var my_dashboard = webix.protoUI(
        {
            name: 'my_dashboard',
            /**
             * @return {webix.ui}
             * @private
             */
            _ui:function(){
                return {
                    rows:[
                        {},
                        {
                            cols:[
                                {},
                                //call of the functuon. It is a good idea to move parts of the UI to a dedicated functions
                                newPlotWidget(),
                                {}
                            ]
                        },
                        {}
                    ]
                }
            },
            /**
             *
             * @param config
             * @constructor
             */
            $init:function(config){
                //extend client config with this widget's ui
                webix.extend(config, this._ui());
                //add some after construction logic
                this.$ready.push(function(){
                    webix.message("My dashboard has been initialized!")
                }.bind(this));//very important to bind function to a proper this object
            }
        }
    // webix.IdSpace is required to isolate ids within this component
    , webix.IdSpace, webix.ui.layout);

    newMyDashboard = function(config){
        return webix.extend({
            view: 'my_dashboard'
        }, config);
    }
})();
```

3. Next we need to register our new dashboard among other platform widgets. For this open **setup.js** in resources/tango_webapp and alter its content:

```javascript
TangoWebapp.ui = {
    _webix_files: [
        "critical_error_no_rest",
        "settings",
        "devices_tree","device_tree",
        "plot", "device_control_panel",
        "tango_host_view",
        "device_view", "device_properties_view", "device_polling_view", "device_events_view",
        "device_attributes_config_view", "device_logging_view",
        "attrs_monitor_view","device_monitor_view","scripting_console",
        "my_dashboard" //<-- add this
    ]
};

if (MVC.Browser.Rhino)
    print("Skipping webix for Rhino");
else if (MVC.env() === 'production') {
    include.add(include.add_defaults('../../apps/tango_webapp/webix')); //this file is created during compression
} else
    include.apply(include, TangoWebapp.ui._webix_files);
```
This step is required due to limitation of Nashorn (see upcoming presentation)

4. Finally lets add our dashboard to Waltz. Open **main_controller.js** in controllers/tango_webapp. And edit its _buildUI_ function:

```javascript
    //add this to buildUI function
    ui_builder.add_mainview_item(
        {
            header: "<span class='webix_icon fa-dashboard'></span> My Dashboard",
            borderless: true,
            body: newMyDashboard({id: 'my_dashboard'})
        });
```

5. Run Tomcat in IntelliJ IDEA (if not yet started and be sure REST is started) and check the result:

![](images/ide_7.png)

### adding plot to the new widget

1. Replace _newPlotWidget_ function from the previous part with the following:

```javascript
    //file: resources/tango_webapp/my_dashboard.js

    //this function is private to this module
    var newPlotWidget=function(){
        return TangoWebapp.ui.newImageView({
            id:'mydashboard.plot',
            gravity: 3
        });
    };
```

Here we use existing _ImageView_ from Waltz platform. In the next step we will add data to it.

2. Let's update our _PlotWidget_ every second. Add this code to _$ready.push(function(){...})_ in my_dashboard.js. 

Change `localhost` to what you have in Waltz if your Tango Host name differs.

Be sure your `sys/tg_test/1` device is exported. If not, execute `/usr/lib/tango/TangoTest test` in Terminal where your Tango Controls locates.


```javascript
    //file: resources/tango_webapp/my_dashboard.js#$init

    //store our plot widget reference for later use
    var plot = $$(this).$$('mydashboard.plot');
    //store attr promise for later use
    var attr = PlatformContext.rest.fetchHost('localhost:10000')
        .then(function(host){
            return host.fetchDevice('sys/tg_test/1');
        }).then(function (device) {
            return device.fetchAttr('double_image_ro')
        });
    //builtin JS function. It will execute attr.read every 1000 ms
    setInterval(function(){
        attr.then(function(attr){
                return attr.read();
            })
            .then(function(value){
                plot.update(value);
            })
            .fail(function(err){
                TangoWebappHelpers.error("Could not read attribute", err);
            });
    }.bind(this),1000);
```

3. Check the result. Switch to Firefox and refresh the page (`F5`):

![](images/ide_8.png)

### Further improvements

1. Use _Runnable_ mixin to perform the routine. Mixin - a block of code that lets us group declarations we may reuse.  

Inject _TangoWebappPlatform.mixin.Runnable_ into _my_dashboard_ view:

```javascript
    //file: resources/tango_webapp/my_dashboard.js#my_dashboard

    //code line # ~76
    , TangoWebappPlatform.mixin.Runnable, webix.ui.layout);//<-- add TangoWebappPlatform.mixin.Runnable
```

2. Insert _run_ method before `$init:function(config){...}`.

```javascript
    //NEW CODE HERE!!!
    run:function(){
        var $$plot = $$(this).$$('mydashboard.plot');
        //note this.
        this.attr.then(function(attr){
            return attr.read();
        })
            .then(function(value){
                $$plot.update(value)
            })
            .fail(function(err){
                TangoWebappHelpers.error("Could not read attribute", err);
            })
    },
    /**
     *
     * @param config
     * @constructor
     */
    $init:function(config){
```


And we change the body of the ` this.$ready.push` function. 

Replace the `this.$ready.push` with following:

```javascript
        this.$ready.push(function(){
            //NOW STORE attr AS PROPERTY
            this.attr = PlatformContext.rest.fetchHost('localhost:10000')
                .then(function(host){
                    return host.fetchDevice('sys/tg_test/1');
                }).then(function (device) {
                    return device.fetchAttr('double_image_ro')
                });
            //start the routine
            this.start();
        }.bind(this));//very important to bind function to a proper this object
```

Note, here we delete _setInterval_ in $ready function and add _run_ method:


Using _TangoWebappPlatform.mixin.Runnable_ will handle a number of situations for you. Like suspending the routine when the widget is not visible. To check this lets use Firefox dev tools:

3. Switch to Firefox and refrech the page (`F5`). Now open dev tools (`F12`) and switch to the _Network tab_:

![](images/ide_9.png)

You will notice a bunch of requests every second. If you switch to _Settings_ tab requests will cease to appear. This is because _TangoWebappPlatform.mixin.Runnable_ implements this functionality.

And of course it is a good practice to extract common functionality and re-use it. You can define your own mixins!!!

4. Using dev tools debugger. Very important feature and skill is to debug the code. Lets have a look what we get from the server in when reading our attribute. Switch to _Debugger_ tab look for _my_dashboard.js_, put a break point and switch back to _My Dashboard_ tab in Waltz:

![](images/ide_10.png)

### Add functional test.

1. First generate a new test stub:

```bash
$>  ./jmvcc jmvc/generate/test functional test_my_dashboard
Generating ... test/functional/test_my_dashboard_test.js

              Done!


              Make sure to add to your application files!

$>
```

2. The later command will add a new file in test/functional folder. Alter its content as follows:

```javascript
new Test.Functional('test_my_dashboard',{
   test_truth: function() {
       var dashboard = {view: 'my_dashboard', id: 'my_dashboard_test'};
       webix.ui({
           view: 'window',
           close: true,
           width: 800,
           height:600,
           body: dashboard
       }).show();

       this.assert(true);
   }
});
```

In this test we will simply open a new webix window with our dashboard.

Now we need to enable this test and run the application in test mode:

3. Add `'test_my_dashboard'` line into apps/tango_webapp/test.js

```javascript
//file: apps/tango_webapp/test.js

include.functional_tests(
    //...
    'tango_webapp/attrs_monitor_view',
    'test_my_dashboard' //<!--
);
```

4. Enable test mode in apps/tango_webapp/index.html:

```html
<!-- file: apps/tango_webapp/index.html-->

<!--<script type="text/javascript" src="../../jmvc/include.js?tango_webapp,development"></script>-->
<script type="text/javascript" src="../../jmvc/include.js?tango_webapp,test"></script> <!-- replace development with test -->
```

5. Switch to Firefox and refresh the page (`F5`). A test console will popup. Wait until all tests are loaded, switch to _Functional_ tab, scroll to _my_dashboard_ test and run it:

![](images/ide_17.png)

//TODO

The final version of the code for this exercise is available [here](https://github.com/tango-controls/tango-webapp/pull/140)

[Live demo](http://ec2-35-156-104-8.eu-central-1.compute.amazonaws.com:8080/workshop-solaris-1)

## 2. Implement custom application

1. Create new jmvc app:

```
$> ./jmvcc jmvc/generate/app my_app
               apps/my_app
Generating ... apps/my_app/compress.js
               apps/my_app/index.html
               apps/my_app/run_unit.js
               apps/my_app/test.js
               apps/my_app.js
               controllers/my_app/main_controller.js

Make sure to add new files to your application and test file!
$>
```

2. Move _my_dashboard.js_ from resources/tango_webapp to resources/my_app folder and copy-n-paste _setup.js_:

![](images/ide_11.png)

**NOTE**: _my_app_ folder may not exist

3. Alter the content of _setup.js_:

```javascript
MyApp.ui = {
    _webix_files: [
        "../tango_webapp/critical_error_no_rest",
        "../tango_webapp/plot",
        "my_dashboard"
    ]
};

if (MVC.Browser.Rhino)
    print("Skipping webix for Rhino");
else if (MVC.env() === 'production') {
    include.add(include.add_defaults('../../apps/my_app/webix')); //this file is created during compression
} else
    include.apply(include, MyApp.ui._webix_files);
```

4. Set up dependencies. Add _include('platform')_ and webix widgets to apps/my_app.js :

```javascript
//file: apps/my_app.js

include('platform')

//...
include(function(){
    //...
    //webix widgets
    include.resources(
        "my_app/setup"
    );
});
```

5. Add webix and plotly libraries (required for ui and plots). Alter _index.html_ in apps/my_app as follows:

```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>My App</title>
    <link rel="shortcut icon" href="../../images/platform/favicon.png">
    <link rel="stylesheet" href="https://cdn.webix.com/5.2/skins/aircompact.css" type="text/css">
</head>
<body oncontextmenu="return false;">
<img id="ajax-loader" style="position: absolute; top: 50%; left: 50%;" src="../../images/platform/ajax-loader.gif">

<script type="text/javascript" src="https://cdn.webix.com/5.2/webix_debug.js"></script>
<script type="text/javascript" src="https://cdn.plot.ly/plotly-latest.js"></script>
<script type="text/javascript" src="../../jmvc/include.js?my_app,development"></script>
</body>
</html>
```

5. Replace _main_controller.js#load_ function with _buildUI_ in controllers/my_app/main_controller.js:

```javascript
buildUI: function(platform){
    var ui_builder = platform.ui_builder;

    ui_builder.add_mainview_item({
        header: "<span class='webix_icon fa-dashboard'></span> My Dashboard",
        borderless: true,
        body: newMyDashboard({id: 'my_dashboard'})
    });
}
```
6. Check the result. Switch to Firefox and navigate to `http://localhost:8080/WaltzDev/apps/my_app/index.html`

![](images/ide_12.png)

The final code for this exercise can be found [here](https://github.com/tango-controls/tango-webapp/pull/141)

### Packaging application

1. Compress my_app. First we need to work around Nashorn. Create _compress.html_ file in apps/my_app:

```html
<html>
<head>

</head>
<body>

<script language="javascript" type="text/javascript" src="../../jmvc/include.js?my_app,compress"></script>
</body>
</html>
```

2. Alter _compress.js_ in apps/my_app:

```javascript
//js apps/my_app/compress.js

MVCOptions = {
    onload: false,
    show_files: true,
    compress_callback: function (total) {
        var collected = MVCOptions.collect(total);
        MVCOptions.save('apps/my_app/collected.js', collected);
        print("Compiler output start >>>>>>");
        MVCOptions.compress('apps/my_app/collected.js', 'apps/my_app/production.js');
        print("<<<<<< Compiler output end.");
        MVCOptions.remove('apps/my_app/collected.js');
        print("Compressed to 'apps/my_app/production.js'.");

        MVCOptions.compress.apply(null,
            MyApp.ui._webix_files.map(function (webix_file) {
                return 'resources/my_app/' + webix_file + '.js';
            }).concat(['apps/my_app/webix.js']));

        print("Compressed to 'apps/my_app/webix.js'.");
        quit();
    },
    env: "compress"
}
load('jmvc/rhino/compression/setup.js');
window.location = 'apps/my_app/compress.html'; //<!-- IMPORTANT
```

3. Now we can compress my_app

```bash
$> ./jmvcc apps/my_app/compress.js
...
<<<<<< Compiler output end.
Compressed to 'apps/my_app/production.js'.
Executing compiler with arguments: [--js, resources/my_app/../tango_webapp/critical_error_no_rest.js, --js, resources/my_app/../tango_webapp/plot.js, --js, resources/my_app/my_dashboard.js, --js_output_file, apps/my_app/webix.js, --strict_mode_input=false]
Compressed to 'apps/my_app/webix.js'.
$>
```

4. Packaging. Create _assemble_ script in the project root folder:

```
var buildDir = "build/work";
$EXEC("ant -f jmvc/ant/build.xml build -Dapp=my_app -DbuildDir=${buildDir}")
echo($OUT)
echo($ERR)
if($EXIT !== 0) exit($EXIT)

$EXEC("ant -f jmvc/ant/build.xml compress-and-move -Dapp=my_app -DbuildDir=${buildDir}")
echo($OUT)
echo($ERR)
if($EXIT !== 0) exit($EXIT)

$EXEC("ant -f jmvc/ant/build.xml copy-webapp -DbuildDir=${buildDir}")
echo($OUT)
echo($ERR)
if($EXIT !== 0) exit($EXIT)

$EXEC("ant -f jmvc/ant/build.xml war -DbuildDir=${buildDir}")
echo($OUT)
echo($ERR)
if($EXIT !== 0) exit($EXIT)
```

And run it: `$> ./jmvcc assemble`

The following output indicates successful execution:

```
...
war:
      [zip] Building zip: /storage/Projects/hzg.wpn/mTangoSDK/tango-webapp/build/distributions/TangoWebapp.war

BUILD SUCCESSFUL
Total time: 0 seconds
$>
```