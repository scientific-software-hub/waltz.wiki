## Prerequisites

1. Install OpenJDK-8 -- Java Development Kit. For Debian/Ubuntu:
```
$> sudo apt-get install openjdk-8-jdk
...
$> java -version
openjdk version "1.8.0_162"
OpenJDK Runtime Environment (build 1.8.0_162-8u162-b12-1~bpo8+1-b12)
OpenJDK 64-Bit Server VM (build 25.162-b12, mixed mode)
```

# I. mTangoREST.server installation guide

__If you use Windows__, visit Tango docs page with [Waltz (ex. TangoWebapp) installation tutorial](http://tango-controls.readthedocs.io/en/latest/tutorials-and-howtos/tutorials/install-tango-webapp.html)

__If you use Linux__, follow next steps.

1. Download [mTangoREST.server-rc4-2.7.jar](https://github.com/Ingvord/mtangorest.server/releases/download/mtangorest.server-rc4-2.7/mtangorest.server-rc4-2.7.jar). Save it in folder where you keep your Tango server executable files (possibly where Starter device can find it), e.g. /home/user/bin.
2. Next to the downloaded _.jar_ create a bash script with the name __TangoRestServer__ (this name is important for the future integration with Astor and other Tango tools) and put there

```bash
#!/bin/bash

echo "Using TANGO_HOST=$TANGO_HOST"

USERNAME=`whoami`
echo "Using USERNAME=$USERNAME"

#enable debug
JAVA_OPTS="-Xmx4G -Xshare:off -XX:+UseG1GC -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5009"
echo "Using JAVA_OPTS=$JAVA_OPTS"

/usr/bin/java -jar $JAVA_OPTS -DTANGO_HOST=$TANGO_HOST /home/$USERNAME/bin/mtangorest.server-rc4-2.7.jar -nodb -dlist test/rest/0
```

3. To make this file executable, in Terminal go to the folder and execute
```
$> chmod 777 TangoRestServer
```
4. Start Tango REST Server by
```
$> ./TangoRestServer
```
5. To test, open new Terminal and execute
```
curl -u "tango-cs:tango" http://localhost:10001/tango/rest/rc4
```



# II. Waltz (ex. TangoWebapp) installation guide

1. Download and extract [Apache Tomcat 8.5.31](https://tomcat.apache.org/download-80.cgi#8.5.31) (_.zip_ – for Windows, _.tar.gz_ – for Linux) in you folder with REST.

2. Download _.war_ file of [Waltz v0.4.2](https://github.com/tango-controls/tango-webapp/releases/download/v0.4.2/TangoWebapp.war) into /home/user/bin/apache-tomcat-8.5.31/webapps/

3. Start Tomcat in Terminal
```
$> cd apache-tomcat-8.5.31/bin/
$> ./startup.sh 
```
4. Open browser and go to http://localhost:8080/TangoWebapp
* login: tango-cs
* pass: tango

Get an error because have to connect to Tango Controls.

5. Set a valid Tango Host. In Waltz go to _Setting_ tab (1) -> _Tango hosts_ box -> put __your__ Tango host -> press "+" (2)

![add tango host](images/client_15.png)




# III. Developing custom application using Waltz (ex. TangoWebapp) platform

## 1. IDE Setup

This section describes how to setup [IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea/download/download-thanks.html?platform=linux) for developing using Waltz (ex. TangoWebapp) platform. Setup for other IDEs should be the same in general.

1. Clone Waltz (ex. TangoWebapp):
```
$> git clone git@github.com:tango-controls/tango-webapp.git
```

OR using https (if you have no github account):

```
$> git clone https://github.com/tango-controls/tango-webapp.git
```

This will create **tango-webapp** folder in the current folder.

2. Open intelliJ IDEA and start a new project using existing source (_File_ -> _New_ -> _Project from existing source..._) and choose cloned tango-webapp folder.

3. Add an artifact to your project: _File_ -> _Project Structure..._

Add a new artifact "+" -> _Web Application: Exploded_ and add **tango-webapp** as _Directory content_ to the artifact:

![](images/ide_3.png)

4. Once new project has been created let's setup Apache Tomcat. Select _Run_ -> _Edit configurations..._

Add a new local Tomcat run configuration:

![](images/ide_1.png)

Setup a new Tomcat application server - just add Apache Tomcat base folder (the one you extracted in [I. mTangoREST.server installation guide](https://github.com/tango-controls/tango-webapp/wiki/TangoWebapp-Workshop@SOLARIS#i-mtangorestserver-installation-guide))

![](images/ide_2.png)

Next you need to add TangoWebapp artifact to Tomcat: open _Deployment_ tab and add artifact:

![](images/ide_4.png)

Set context - this is what defines URL at which Waltz will be accessible e.g. `http://localhost:8080/WaltzDev`:

![](images/ide_6.png)

Finally switch back to _Server_ tab and choose _Update classes and resources_ on _Frame deactivation_:

![](images/ide_5.png)

the later will allow source update on the fly i.e. changes to _.js_ files will be fetched by Tomcat automatically once you switch to the browser.

Now IntelliJ IDEA is ready for development

## 2. Implementing simple custom Dashboard

In this section we will first develop a new widget (Dashboard) and integrate it into Waltz. Next we will create a small custom application with this dashboard.

### Adding new widget

1. Create new _.js_ file in resources/tango_webapp and name it **my_dashboard.js**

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
    , webix.ui.layout);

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

2. Let's update our _PlotWidget_ every second. Add this code to _$ready.push(function(){...})_ in my_dashboard.js. Change `localhost` to what you have in Waltz if your Tango Host name differs to what you have in Waltz:

```javascript
    //file: resources/tango_webapp/my_dashboard.js#$init

    //store our plot widget reference for later use
    var plot = $$('mydashboard.plot');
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

1. Use _Runnable_ mixin to perform the routine. Inject _TangoWebappPlatform.mixin.Runnable_ into _my_dashboard_ view:

```javascript
    //file: resources/tango_webapp/my_dashboard.js#my_dashboard

    //code line # ~76
    , TangoWebappPlatform.mixin.Runnable, webix.ui.layout);//<-- add TangoWebappPlatform.mixin.Runnable
```

2. Replace _setInterval_ in $ready function with _run_ method:

```javascript
    //NEW CODE HERE!!!
    run:function(){
        //note this.
        this.attr.then(function(attr){
            return attr.read();
        })
            .then(function(value){
                $$('mydashboard.plot').update(value)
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
        //extend client config with this widget's ui
        webix.extend(config, this._ui());
        //add some after construction logic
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
    }
```

Using _TangoWebappPlatform.mixin.Runnable_ will handle a number of situations for you. Like suspending the routine when the widget is not visible. To check this lets use Firefox dev tools:

3. Switch to Firefox and refrech the page (`F5`). Now open dev tools (`F12`) and switch to the _Network tab_:

![](images/ide_9.png)

You will notice a bunch of requests every second. If you switch to _Settings_ tab requests will cease to appear. This is because _TangoWebappPlatform.mixin.Runnable_ implements this functionality.

And of course it is a good practice to extract common functionality and re-use it. You can define your own mixins!!!

4. Using dev tools debugger. Very important feature and skill is to debug the code. Lets have a look what we get from the server in when reading our attribute. Switch to _Debugger_ tab look for _my_dashboard.js_, put a break point and switch back to _My Dashboard_ tab in Waltz:

![](images/ide_10.png)

5. Adding functional test

//TODO

The final version of the code for this exercise is available [here](https://github.com/tango-controls/tango-webapp/pull/140)

[Live demo](http://ec2-35-156-104-8.eu-central-1.compute.amazonaws.com:8080/workshop-solaris-1)

### Implement custom application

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

4. Set up dependencies. Add _include('platform')_ and widgets to apps/my_app.js :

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

5. Add webix and plotly libraries. Alter _index.html_ in apps/my_app as follows:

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

5. Replace _main_controller.js#load_ function with _buildUI_ in controllers/my_app:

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

- - - - - - - - - - - - - - - - - -
## More information:

Tango Controls docs - [Tango REST API](http://tango-controls.readthedocs.io/en/latest/development/advanced/rest-api.html)
