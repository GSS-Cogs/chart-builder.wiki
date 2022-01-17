# Welcome to the Chart Builder development wiki!

The purpose of this wiki is to provide a narrative of the development work carried out to create the chart builder. It documents the development process, design considerations, technology choices, other contextual information and links to resources. The wiki is intended as a technical reference for future developers and other project stakeholders.

## Chart Builder - Objectives
 
Chart builder is a proof-of-concept (POC) tool intended to allow users to publish statistical charts from a variety of data sources. The project is in an innovation phase and will go through a series of design iterations layering in additional features and capability.

Once complete the POC will be integrated into a Content Management System (Plone) via its front-end publishing environment (Volto). This integration will be either as a Volto Add-On or as a direct React component integration.

A specific list of objectives for the POC are:

* Enable users to quickly and easily publish high quality charts from a selectable data source
* The system should be flexible to accept a diverse range of data 
* Implement the POC in awareness of the technical constraints and framework of Plone/Volto so that integration effort is minimal

 
## User Interface and Experience Design

The UI/UX design is specified here:

https://ons-idp.atlassian.net/wiki/spaces/UT/pages/179929099/Chart+Builder

## Development Log

Our starting point was to understand the objectives for the Chart Builder project, who the intended users are, what are some of the basic constraints and how we could separate the work into distinct phases delivering useful iterations of the product at each phase.

We quickly understood that there are potentially a very large number of factors to consider in designing and implementing the chart builder. 

Key ways we can manage the complexity are:

* Fast iteration and feedback cycles between design and development 
* Start with a small set of chart types and properties
* Consider how we can keep the chart configurator aspect of the UI clean by limiting the overall number of visible choices shown at a time
* Identify natural sequences of user actions (e.g. select data first, select chart type second, select chart subtype next, etc.)
* Attempt to constrain the set of chart configurations to a useful subset of the total possible configurations. 





## Relevant resources

#### https://data.gov.uk/
Searchable catalogue of UK Government open data


#### https://style.ons.gov.uk/category/data-visualisation/
ONS guidance on creating charts


#### https://style.ons.gov.uk/category/data-visualisation/interactives-chart-animations-dashboards/
ONS guidance on creating interactive charts

#### https://rawgraphs.io/
RAWGrapghs - example of a chart builder tool

#### https://nivo.rocks/
nivo - example of a high quality chart components library

#### https://digital-agenda-data.eu/
Examples of EU data visualisations based on open data
