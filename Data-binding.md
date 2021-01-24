| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Report authoring overview](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/report-authoring-overview). |

# Visual data binding
With the visual data binding API you can control the data that's displayed in a report visual.
## Get capabilities
Retrieves the visual's metadata.
### Report Level
#### API
```javascript
/**
* @param visualType
* @returns {Promise<models.IVisualCapabilities>}
*/
getVisualCapabilities(visualType: string): Promise<models.IVisualCapabilities>
```
#### Sample
```javascript
report.getVisualCapabilities('barChart')
  .then(capabilities => {
     ...
});
```
### Visual Level:
#### API
```javascript
/**
* Get the visual's type capabilities
* @returns {(Promise<models.IVisualCapabilities>)}
*/
getCapabilities(): Promise<models.IVisualCapabilities> {
```
#### Sample
```javascript
visual.getCapabilities()
  .then(capabilities => {
     ...
});
```
`getCapabilities` and `getVisualCapabilities` returns `IVisualCapabilities`:
```javascript
export interface IVisualCapabilities {
  // Defines what roles the visual expects, and how those roles should be populated. This is useful for visual generation/editing.
  dataRoles?: IVisualDataRole[];
}
```
dataRoles defines what roles the visual expects, and how those roles should be populated. 
This data is required when using the following visual data binding APIs as each of these expects the target dataRole `name` as input parameter.

dataRoles are represented by the `IVisualDataRole` interface:
```javascript
interface IVisualDataRole {
  // Unique name for the VisualDataRole
  name: string;
 
  // Indicates the kind of role.
  kind: VisualDataRoleKind;

  // Indicates the visual preference on what role kind to use
  kindPreference?: VisualDataRoleKindPreference;

  // The display name of the role.
  displayName?: string;

  // The tooltip text
  description?: string;
}
```
Retrieving visual metadata is available for Native visuals or Custom visuals that are installed on the report.

## Add data field
Binds a data field to one of the visual's dataRoles.
### API
```javascript
/**
* Adds a field to a data role.
* @param dataRole - the name of the target data role.
* @param dataField - the field to add to the data role. The field can be a column, column with aggregation, measure, hierarchy, or hierarchy with aggregation.
* @param index - Optional. The index at which data field should be added. Default: the field is added last.
*/
addDataField(dataRole: string, dataField: models.IBaseTarget, index?: number): Promise<models.IError>
```
Please note that dataRole parameter is the dataRole `name` property. Get Capabiliteis API can be used to retreive the available dataRoles and names.
### Sample
```javascript
const dataField: pbi.models.IColumnTarget = {
  $schema: "http://powerbi.com/product/schema#column",
  table: "Store",
  column: "Name"
};

visual.addDataField('Category', dataField).
  .catch(errors => {
    // Handle error
  });
```
#### Constructing data fields:
ITarget interfaces describe a data field. Visual's API supports the following data field types: 
* column
* column aggregation
* measure
* hierarchy level
* hierarchy level aggregation
```javascript
ITarget = (IColumnTarget | IHierarchyLevelTarget | IMeasureTarget | INotSupportedTarget | IColumnAggrTarget | IHierarchyLevelAggrTarget);
```
#####  Sample of data fields
```javascript
const column: pbi.models.IColumnTarget = {
  $schema: "http://powerbi.com/product/schema#column",
  table: "Store",
  column: "Name"
};
```
```javascript
const columnAggregation: pbi.models.IColumnAggrTarget= {
  $schema: "http://powerbi.com/product/schema#columnAggr",
  table: "Store",
  column: "Name",
  aggregationFunction: "Count" // Optional, if not supplied default is used.
};
```
> Note: If no `aggregationFunction` is supplied, the default one is applied based on the visual.
```javascript
const measure: pbi.models.IMeasureTarget = {
  $schema: "http://powerbi.com/product/schema#measure",
  table: "Store",
  measure: "SalesAmount"
};
```
```javascript
const hierarchyLevel: pbi.models.IHierarchyLevelTarget= {
  $schema: "http://powerbi.com/product/schema#hierarchyLevel",
  table: "Sales",
  hierarchy: "OrderDate",
  hierarchyLevel: "Month"
};
```
```javascript
const hierarchyLevelAggr: pbi.models.IFilterColumnAggrTarget= {
  $schema: "http://powerbi.com/product/schema#hierarchyLevelAggr",
  table: "Sales",
  hierarchy: "OrderDate",
  hierarchyLevel: "Month",
  aggregationFunction: "Count"
};
```
> Note: To apply Date table data fields, use `IColumn` structure. Learn more about Date tables [here](https://docs.microsoft.com/en-us/power-bi/desktop-date-tables).
### Get data fields
Gets all of the data fields that are currently applied on a dataRole.
#### API
```javascript
/**
* Gets a list of fields defined in a data role.
* @param dataRole - a name of a data role.
* @returns a list of the data role fields.
*/
getDataFields(dataRole: string): Promise<models.IBaseTarget>
```
#### Sample
```javascript
visual.getDataFields('Category')
	.then(dataField => {
     ...
});
```

### Remove data fields
Removes one of a dataRole's data fields by index.
```javascript
/**
* removes a data role field.
* @param dataRole - the name of the target data role.
* @param index - the index of the enrty to delete.
*/

removeDataField(dataRole: string, index: number): Promise<models.IError>
```
#### Sample
```javascript
visual.removeDataField('Category', 2)
  .catch(errors => {
    // Handle error
});
```

### Get data field display name
Gets the display name of one of a dataRole's data fields by index.
#### API
```javascript
/**
* Gets the display name of a data role field.
*
* @param dataRole - the name of the target data role.
* @param index - the data field index.
*/
getDataFieldDisplayName(dataRole: string, index: number): Promise<string>;
```
#### Sample
```javascript
visual.getDataFieldDisplayName('Category', 1)
	.then(dataFieldDisplayName => {
     ...
});
```

### Set data field display name
Sets a new display name to one of the dataRole's data fields by index.
#### API
```javascript
/**
* Sets the display name of a data role field.
*
* @param dataRole - the name of the target data role.
* @param index - the index at which data field should be renamed.
* @param newDisplayName - the new display name for the data role field.
*/
setDataFieldDisplayName(dataRole: string, index: number, newDisplayName: string): Promise<IError>;
```
#### Sample
```javascript
visual.setDataFieldDisplayName('Category', 1, 'New Display Name')
  .catch(errors => {
    // Handle error
});
```

## Retrieve data field index
`getDataFields` can be used to retrieve the index of the data field. 
The index of the target in `getDataFields` result array is the same as the index for removal.


## Aggregation Function
For column aggregation and hierarchy level aggregation data fields, it is possible to determine the aggregation function. Possible values of aggregation functions are: 
* DoNotSummarize
* Avg
* Count
* Min
* Max
* CountNonNull
* Median
* StandardDeviation
* Variance