| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Report authoring overview](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/report-authoring-overview). |

# Visualization APIs
With visualization API you can add, remove and change visuals.
## Create Visual
Adds a new visual to a report page with a default or custom layout. 
#### API
```javascript
/**
* Creates an empty visual of a specific type. You can find a list of native visual types [here](https://github.com/microsoft/powerbi-report-authoring/wiki/Visualization#available-native-visuals)
* IMPORTANT: Visuals which are not installed in visualization pane cannot be added.
* This is true for custom visuals that are not installed and native visuals that were uninstalled.
* @param visualType - The type of the visual to create.
* @param layout – Optional. The layout which will be applied to the new visual. Default: a best effort to put a new visual in an empty space on the canvas.
* @param autoFocus – Optional. Focus on the new visual after creation.
* @returns {visual}
*/
createVisual(visualType: string, layout?: models.IVisualLayout, autoFocus?: boolean): Promise<models.ICreateVisualResponse>
```
The returned value contains an object that represents the newly created visual. 
Extract this object from the response and use visual data binding and properties APIs to edit the visual according to your needs.
Learn more about [visual data binding](https://github.com/microsoft/powerbi-report-authoring/wiki/Data-binding) and [visual properties](https://github.com/microsoft/powerbi-report-authoring/wiki/Properties) APIs
```javascript
interface IVisualResponse {
  visual: IVisual;
}

interface ICreateVisualResponse extends IVisualResponse {}
```
#### Code samples 
Create a new area chart visual on the report page, using a custom layout without focusing on it:
```javascript
const customLayout: pbi.models.IVisualLayout {
	width: 1600,
	height: 1200
}

page.createVisual('areaChart', customLayout, false /* autoFocus */)
  .then(createVisualResponse => {
	  ....
});
```
Learn how to create custom layouts [here](https://github.com/microsoft/PowerBI-JavaScript/wiki/Custom-Layout)

Create a new area chart visual on the report page, using default layout:
```javascript
page.createVisual('areaChart')
  .then(createVisualResponse => {
	  ....
});
```
## Change Visual Type
Changes an existing visual type. You can find a list of native visual types [here](https://github.com/microsoft/powerbi-report-authoring/wiki/Visualization#available-native-visuals)
#### API
```javascript
/**
* Changes the visual type of an existing visual.
* @param visualType – a new visual type.
*/
changeType(visualType: string): Promise<void>
```
#### Code sample
```javascript
visual.changeType('pieChart')
  .catch(errors => {
    // Handle error
  });
```
## Remove Visual
Removes a visual from a report page.
#### API
```javascript
/**
* Deletes a visual by a visual name.
* @param visualName – The name of the visual to delete.
*/
deleteVisual(visualName: string): Promise<void> 
```
#### Code sample
```javascript
page.deleteVisual('visualName')
  .catch(errors => {
    // Handle error
  });
```

#### Limitations
* Visual creation APIs are available only after the report was rendered. 
Listen on report `rendered` event and trigger visual authoring APIs only after it was fired.
Learn more about event handling [here](https://github.com/microsoft/PowerBI-JavaScript/wiki/Handling-Events)

* Only visuals which are installed in visualization pane can be added to the report.
The installed visuals are native visuals , and custom visuals that were installed from the marketplace or imported from a file. 
`createVisual` or `changeType` will fail if the target visual type is not installed.

* Different visual types have different data binding rules, so if any data fields were applied to a visual and `changeType` is being used, then the data fields might be mapped to a different dataRole, if such a mapping is defined on the visual type metadata.
If no such mapping exists between the visual types, `changeType` will fail.
 Learn more about visual data binding [here](https://github.com/microsoft/powerbi-report-authoring/wiki/Data-binding)

## Available native visuals
* actionButton
* animatedNumber
* areaChart
* barChart
* basicShape
* card
* multiRowCard
* clusteredBarChart
* clusteredColumnChart
* columnChart
* comboChart
* dataDotChart
* dataDotClusteredColumnComboChart
* dataDotStackedColumnComboChart
* donutChart
* funnel
* gauge
* hundredPercentStackedBarChart
* hundredPercentStackedColumnChart
* image
* lineChart

* lineStackedColumnComboChart
* lineClusteredColumnComboChart
* map
* filledMap
* ribbonChart
* shapeMap
* treemap
* sunburst
* pieChart
* realTimeLineChart
* scatterChart
* stackedAreaChart
* table
* matrix
* tableEx
* pivotTable
* accessibleTable
* slicer
* filterSlicer
* textbox
* waterfallChart
* cheerMeter
* consoleWriter
* helloIVisual
* scriptVisual
* pythonVisual
* kpi
* keyDriversVisual
* distributionFactorsVisual
* bingSocialTweets
* bingSocialNews
* heatMap
* dataViewer
* debugVisual