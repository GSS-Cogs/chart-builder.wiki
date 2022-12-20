As Chart Builder evolves to meet the requirements of new business domains, datasets and visualisations the number of chart properties available to content creators increases. 

**Chart properties fundamentals:**

* Properties in Chart Builder are arranged in sections (both in the side panel in the UI and in the data structures that are used to represent the properties). Each section has a name and one or more properties. Properties in turn each have a name and a value (a key-value pair).

* We use a schema `ChartPropertiesSchema.ts` to declaratively specify chart properties to render in the properties side panel - this avoids the need to hard-code properties and also allows properties to easily be re-ordered in the side panel by devs. 

* In the Volto chart builder add-on the properties for each chart are stored in the Volto block state as JSON.

**Properties Migration**

A benefit of using this schema based approach to maintaining the chart properties is that the schema can be used to update the properties of chart instances created using an earlier version of the schema. The volto add-on version of chart builder contains migration logic to do just this.  

An explanation the migration logic is provided in `chartPropertiesMigrator.js` of `volto-chart-builder` but in very simple terms the migration logic maps through the ChartPropertiesSchema and updates the stored properties and property sections of that chart to match the schema. 

  


