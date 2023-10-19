![thermo-title](https://user-images.githubusercontent.com/43282496/161096690-83c352e5-8533-4431-8001-574507b07661.png)

<a href="https://nodered.org/" target="_blank">Node-RED</a> UI Widget Thermometer node for <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a>. Easy to use for display temperature on Node-RED Dashboard.

![palette-node](https://user-images.githubusercontent.com/43282496/161101718-45647537-3276-478a-a76f-dc51c96eb113.png)

### Getting Started
1. First, install <a href="https://nodered.org/docs/getting-started/local" target="_blank">Node-RED</a> by follow Node-RED installation guideline.

2. Install <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a> by follow Node-RED Dashboard installation guideline.

3. Install this package at user data directory `~/.node-red`

```
npm install @studiobox/node-red-contrib-ui-widget-thermometer
```

4. Start Node-RED 

```
node-red
```

### Dashboard Example

![example-thermometer](https://user-images.githubusercontent.com/43282496/161102321-09b2e6f7-9550-4e2e-b0ed-f0b92f146525.png)

### Usage

#### Add UI Widget Thermometer Node

![usage-add-node](https://user-images.githubusercontent.com/43282496/161103933-751d9e48-ce4c-49b1-b8c5-1f782d6157a5.png)

#### Node Settings

![widget-settings](https://user-images.githubusercontent.com/43282496/159112367-83c602d5-632b-47f0-a1ab-3ce5591e8b89.png)

![number-of-color](https://user-images.githubusercontent.com/43282496/209892502-e8c570b5-2eab-4f65-ac3e-17dd3f7caf0b.png)

![decimal-of-temp](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/775e195c-aae7-4571-b34c-c6a69294a80b)

![set display percentage](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/77e75b57-28fc-4c03-82e6-9906182116e1)

![set font size current temp](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/f7a96d55-8cb7-448a-9de7-5921580b4f0a)

#### Widget Display

![widget-display](https://user-images.githubusercontent.com/43282496/159112338-5bddcab9-baf8-430f-90e5-9b3fe030bb83.png)

![display-decimal](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/be89db42-bd53-4053-b477-d2bc241bea84)

![dsiplay hide-show percentage](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/226b38d2-7070-4b29-8aef-6f0765faf7ec)

![set font size current temp](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-thermometer/assets/43282496/d690dd64-6332-49fa-90ae-87d2a026a0dc)

#### Description

* No. `1` : Title - Thermometer's title
* No. `2` : Top Area Color - Thermometer's mercury color at top area
* No. `3` : Middle Area Color - Thermometer's mercury color at middle area
* No. `4` : Bottom Area Color - Thermometer's mercury color at bottom area
* No. `5` : Min. Temperature - Mininum temperature of thermometer for display
* No. `6` : Max. Temperature - Maxinum temperature of thermometer for display
* No. `7` : Unit - Unit for display, includes °C and °F
* No. `8` : Scale - Thermometer size for display, includes 'normal' and 'small'
* No. `9` : Number of colors - Able to choose number of color(s) for display on mercury, 1-3 color(s)
* No. `10` : Decimal(s) of Temp. - Able to use temperature value with decimal(s) for display, 0-3 decimal(s)
* No. `11` : Display level % - Able to set display level percentage (Hide/Show).
* No. `12` : Current Temp. Size - Able to set current temperature font size for display (1.2 to 3.2 step 0.2).

### API Input
Using `msg` object.

| Property     | Mandatory   | Type      | Description |
| ------------ |:-----------:|:---------:| ----------- |
| payload      | Yes         | `Number` | Temperature value for display on thermometer |

*Remark*

*If payload has value more than Max. Temperature settings, result thermometer mercury height at 100%.And if payload has value less than Mix. Temperature settings, result thermometer mercury height at 0%.*

### Usage Examples

After install, see usage examples at Node-RED Import menu. Examples at `@studiobox/node-red-contrib-ui-widget-thermometer`.

### Change Logs

[See change logs detail](./Change-Logs)