## Overview
This wiki page describes how NESP hub's charts can be configured from a chart config. NESP charts can be found at https://biocollect.ala.org.au/nesp/report/chartList and cam only be viewed by ALA admins and NESP hub admins.

## Chart Config Location
NESP chart config can be found in 'Static pages' of NESP hub under the entry 'fielddata.dashboard.dashboardConfig' in JSON format

## Configuring charts

### How do I configure the number of charts to show per row?
This can be changed at "chartjsPerRowSelected" variable. Currently it is set at 3

### How do I add a new chart?
All charts are contained in a JSON array called chartList. A new chart will be adding a new JSOn object to the array.

  "chartjsPerRowSelected": 3,
  "chartList": [
    {
      "chartOptions": ...
    },
    {
      // ADD NEW CHART HERE
    }
  ]

## How do I configure the chart type?
Chart type can be configured under chartOptions.type

      "chartOptions": {
        "type": "bar"


    



