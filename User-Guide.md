# User Guide

//TODO explain interface


# How tos...

## Add new Tango host

1. Open __Settings__ tab
2. In the `Tango host` widget type new tango host {host}:{port}
3. Click on `+` button 



__NOTE__ Devices tree updates when new tango_host is added

## Add devices to Tango host

1. Open __Settings__ tab
2. In the `Tango Server Wizard` widget fill in the required data

![TODO image](images/server_wizard.png)

__NOTE__ Tango host must be selected prior adding devices, just click on the desired Tango host in `Tango hosts` widget

3. In the `Tango Server Wizard` widget fill in the required data
4. Click `Create new Tango devices...` button

__NOTE__ Devices tree updates when new tango_host is added

## Set devices filters

1. Open __Settings__ tab

2. Set desired Tango devices filter e.g. _"sys/*/*"_ or _"sys/tg_test/*"_

3. Click `Apply filters` button

![Devices filter](images/devices_filter.png)

__NOTE__ this filter affects the way TangoWebapp fetches devices from the Tango REST server i.e. it fetches only non-filtered devices.

__NOTE__ this filter may contain several values, they will be merged

## How to filter Devices tree

Devices tree filter is just a simple text filter that filters the tree by the text e.g. _"sys"_ or _"tg"_. This does not affect interaction with the server.


## Devices tree switch to device tree (attrs, cmds, pipes)

- Add attr to dashboard

## Dashboard

- filter
- remove
- plot
- is updated only when visible
- limitation devices number ??? (~10)
- status icon
- readonly (writing attributes in device control panel); 
- device control panel updates automatically when attribute is selected in the list

## Devices tree context menu

## Device monitor 

- different from dashboard - all attributes of the device all ready added

## Device properties view

- describe each in two words
- update attributes config (requires)

## Device control panel

- header (device name + exported)
- filter by content
- execute command
- read/write/plot attribute
- read pipe

## bottom toolbar

- request status
- user log
- application log
- github

## top toolbar

- user name (opens settings)
- log out

# Advanced features

## Change Tango REST API URL

1. Open Settings tab

## Scripting console

### read attribute

```javascript
return PlatformContext.rest.fetchHost('localhost:10000')
  .then(host => host.fetchDevice('sys/tg_test/1'))
  .then(device => device.fetchAttr('double_scalar'))
  .then(attr => attr.read())
  .then(value => value.value)
```


