## Zabbix Configuration Structure
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration.png]]

## User Login
In order to access the Zabbix web interface, users must first navigate to [Ohio University's zabbix server](https://zabbix.its.ohio.edu/zabbix) and provide necessary login information. Anonymous users can select the “sign in as guest” below the login form if they only need to view data or graphs.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_login.png]]

## Dashboard
This will take users to the Zabbix dashboard which displays general server information and problems. However, server problems will not be viewable to anonymous users (guests).

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_dashboard.png]]

## Latest Data
To view graphs of individual “items” (ex. Temperature, Humidity, Pressure), users must navigate to “Latest Data” under the “Monitoring” tab. When first accessing the page, users will need to select filter options to view desired data.

All Ohio University Green Roof related “hosts” (green roof data loggers) will be children of the “OUGR Data Loggers” host group. Specific Ohio University Green Roof hosts will need to be selected as well.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_latest_data.png]]

## Viewing Data and Graphing
The “Latest Data” page provides the most recent entry value, the change from the last entry’s value, the timestamp of the entry, and a “graph” link to the simple graph of each individual item. After clicking the graph link, users can select the span of data they’d like to view. Selecting a time range can also be done by horizontally highlighting sections of the graph (this will initiate a new query). 

Users also have the option of displaying data as plain text. In the top right corner, change “View as Graph” to “View as Values” then select “As plain text.” This option, however, can only display the past 1,000 entries. 

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_simple_graph.png]]

For greater control of graph display, the “Graphs” tab (configuration will be discussed later) should be used. The “Graphs” tab enables greater control of graph axes along with the ability to graph multiple items. To access the “Graphs” page, navigate to monitoring/graphs, then at the top of the page select a specific pre-configured graph.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_graphs.png]]