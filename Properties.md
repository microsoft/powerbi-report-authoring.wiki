| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Report authoring overview](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/report-authoring-overview). |

# Visual Properties

## Definitions

```javascript
export interface IVisualPropertySelector {
  objectName: string;
  propertyName: string;
}
```
Defines a selector for the property.
objectName: the name of the object (for example: "title").
propertyName: the name of the property within the object (for example: "titleText").

```javascript
export interface IVisualPropertyValue {
  schema?: string;
  value: any;
}
```
Defines a property value.
schema: defines the type of the value, currently we have two schemas available:
* Property schema: `"http://powerbi.com/product/schema#property"` used to define a property.
* Default schema: `"http://powerbi.com/product/schema#default"` used to define default value.

```javascript
export interface IDefaultProperty {
}
```
Defines the type of a default value.

```javascript
export interface IThemeColorProperty {
  id: number;
  shade: number;
}
```
Defines the type of theme color property.
id: the id of the theme color
shade: defines the percent of the color shade (values between -1 to 1)

For example:  
[[images/themeColorId.PNG]]  

to define Theme color 5, 20% lighter, as you can see in the picture above, the object should be defined as follows:
```javascript
let themeColorProperty: IThemeColorProperty = {
  id: 5;
  shade: 0.2;
};
```

Legend postion and Alignment constansts:
```javascript
export const TextAlignment = {
  Left: 'left',
  Center: 'center',
  Right: 'right',
};

export const LegendPosition = {
  Top: 'Top',
  Bottom: 'Bottom',
  Right: 'Right',
  Left: 'Left',
  TopCenter: 'TopCenter',
  BottomCenter: 'BottomCenter',
  RightCenter: 'RightCenter',
  LeftCenter: 'LeftCenter',
};
```
## Default Property Value
If a property was not changed (using either the UI or the API), it's value is defined as "Default Property Value", both on `getProperty` and on `setProperty` functions.

Default property value is defined as following:
```javascript
const defaultValue = {
    schema: "http://powerbi.com/product/schema#default",
    value: <models.IDefaultProperty>{}
};
```

## API
(See the section below on <a href="#availableProperties">Available Properties</a> for the currently supported properties)

### Retrieving a property:
```javascript
const selector: models.IVisualPropertySelector = { ... };

visual.getProperty(selector)
 .then(propertyValue => {
     ...
 });
```

### Setting a property:
```javascript
const selector: models.IVisualPropertySelector = { ... };
const propertyValue: models.IVisualPropertyValue = { ... };

visual.setProperty(selector, propertyValue)
  .catch(errors => {
    // Handle error
  });
```

### Resetting a property:
```javascript
const selector: models.IVisualPropertySelector = { ... };

visual.resetProperty(selector);
```
### Code sample
```javascript
report.getPages()
  .then(function (pages) {

      // Retrieve active page.
      var activePage = pages.find(function (page) {
          return page.isActive
      });

      activePage.getVisuals()
        .then(function (visuals) {

            // Retrieve the wanted visual. (replace "VisualContainer1" with the requested visual name)
            var visual = visuals.find(function (visual) {
                return visual.name == "VisualContainer1";
            });

            const selector: models.IVisualPropertySelector = { 
                objectName: "title",
                propertyName: "alignment"
            };

            const propertyValue: models.IVisualPropertyValue = {
                schema: "http://powerbi.com/product/schema#property",
                value: "center" // models.TextAlignment.Center
            };
            
            visual.setProperty(selector, propertyValue)
                .catch(errors => {
                    // Handle error
                    console.log(errors);
                });
        });
  });
```
## <a name="availableProperties">Available Properties</a>
> Note: the table below refers to native visuals only. Please see the section below regarding custom visuals.

| Object name  | Property name   | Types                          |
|--------------|-----------------|--------------------------------|
| tooltip      |                 |                                |
|              | visible         | Boolean                        |
|              | valueColor      | Hex color, IThemeColorProperty |
|              | labelColor      | Hex color, IThemeColorProperty |
|              | textSize        | Number                         |
|              | fontFamily      | String                         |
|              | backgroundColor | Hex color, IThemeColorProperty |
|              | transparency    | Number                         |
| background   |                 |                                |
|              | visible         | Boolean                        |
|              | color           | Hex color, IThemeColorProperty |
|              | transparency    | Number                         |
| visualHeader |                 |                                |
|              | visible         | Boolean                        |
|              | backgroundColor | Hex color, IThemeColorProperty |
|              | border          | Hex color, IThemeColorProperty |
|              | transparency    | Number                         |
|              | iconColor       | Hex color, IThemeColorProperty |
| border       |                 |                                |
|              | visible         | Boolean                        |
|              | color           | Hex color, IThemeColorProperty |
|              | radius          | Number                         |
| lockAspect   |                 |                                |
|              | enabled         | Boolean                        |
| title        |                 |                                |
|              | visible         | Boolean                        |
|              | alignment       | String (TextAlignment)         |
|              | fontColor       | Hex color, IThemeColorProperty |
|              | textSize        | Number                         |
|              | fontFamily      | String                         |
|              | backgroundColor | Hex color, IThemeColorProperty |
|              | titleText       | String                         |
| legend       |                 |                                |
|              | visible         | Boolean                        |
|              | position        | String (LegendPosition)        |
| dataLabels   |                 |                                |
|              | visible         | Boolean                        |
| categoryAxis |                 |                                |
|              | visible         | Boolean                        |
| valueAxis    |                 |                                |
|              | visible         | Boolean                        |

### Custom visuals properties
Custom visuals defines their own properties, therefore, to find the objectName and propertyName, you should check the custom visual source code.
Custom visuals code is open source, their repository can be find on github.

For example: looking at the custom visual **"Mekko Chart"**,
you can find the open source repo: https://github.com/microsoft/powerbi-visuals-mekkochart
on `src/visual.ts` you can see the defined `Properties`.
https://github.com/microsoft/powerbi-visuals-mekkochart/blob/master/src/visual.ts

updated to June 2019, the defined properties are:
```javascript
public static Properties: MekkoChartProperties = <MekkoChartProperties>{
        dataPoint: {
            defaultColor: { objectName: "dataPoint", propertyName: "defaultColor" },
            fill: { objectName: "dataPoint", propertyName: "fill" },
            showAllDataPoints: { objectName: "dataPoint", propertyName: "showAllDataPoints" },
            categoryGradient: { objectName: "dataPoint", propertyName: "categoryGradient" },
            colorGradientEndColor: { objectName: "dataPoint", propertyName: "colorGradientEndColor" },
            colorDistribution: { objectName: "dataPoint", propertyName: "colorDistribution" }
        },
        columnBorder: {
            show: { objectName: "columnBorder", propertyName: "show", },
            color: { objectName: "columnBorder", propertyName: "color" },
            width: { objectName: "columnBorder", propertyName: "width" }
        },
        sortSeries: {
            enabled: { objectName: "sortSeries", propertyName: "enabled", },
            direction: { objectName: "sortSeries", propertyName: "direction" },
            displayPercents: { objectName: "sortSeries", propertyName: "displayPercents" }
        },
        sortLegend: {
            enabled: { objectName: "sortLegend", propertyName: "enabled", },
            direction: { objectName: "sortLegend", propertyName: "direction" },
            groupByCategory: { objectName: "sortLegend", propertyName: "groupByCategory" },
            groupByCategoryDirection: { objectName: "sortLegend", propertyName: "groupByCategoryDirection" }
        },
        xAxisLabels: {
            enableRotataion: { objectName: "xAxisLabels", propertyName: "enableRotataion", },
        },
        categoryColors: {
            color: { objectName: "categoryColors", propertyName: "color" },
        }
    };
```
> Note: dataPoint property is not supported.

