# Welcome to the US-2014 dataset wiki

This wiki details the process required to generate the US-2014 dataset form it's sources - public DOT data collected from [BTS.gov](http://www.rita.dot.gov/bts/). A vertica database is assumed. For each component the DDL (create tables and views) is followed by the process required to generate the common data used by all scenarios and then by the specific steps required to generate the scenario-specific data. Throughout, we use two schemas. __airlines__ for staging and __scenarioDB_USA__ for the final dataset.

This process is done in two phases: In the first one we create the schema of the data tables and insert initial data into the tables, which will be the basis for creating scenarios.

In the second phase we create the scenarios and generate scenario-specific data.

1. [Creating Tables and Generating Base Data](AdirDataset)
2. [Creating Scenarios](Scenarios)
3. [Creating Itineraries](Itineraries)

