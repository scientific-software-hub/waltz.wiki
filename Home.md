#How to add new webix component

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

    var devices_tree = webix.protoUI({...})

})();
```