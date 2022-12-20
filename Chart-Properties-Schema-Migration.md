As Chart Builder evolves to meet the requirements of new business domains, datasets and visualisations the number of chart properties available to content creators increases. 

**A reminder of some of the fundamentals of the chart properties:**

* Properties in Chart Builder are arranged in sections (both in the side panel in the UI and in the data structures that are used to represent the properties). Each section has a name and one or more properties. Properties in turn each have a name and a value (a key-value pair).

* We use a schema `ChartPropertiesSchema.ts` to declaratively specifiy chart properties to render in the properties side panel - this avoids the need to hard-code properties and also allows them to easily be re-ordered in the side panel by devs. 

* In the Volto chart builder add-on the properties for each chart are stored in the Volto block state as JSON.

To allow existing chart content in the Data Driven CMS to stay up to date it is necessary to migrate the chart properties to match the  

