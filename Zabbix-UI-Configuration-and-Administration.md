# Overview and Terminology
In order to access zabbix configuration or administration, users must login as a zabbix administrator (otherwise configuration/ administration options will not be visible). Administrators have the ability to configure host groups (OUGR Data Loggers), hosts (purpleAir_36031, redKestrel, campbellsci), items (Temperature, Humidity), applications (logical item groups), and multiple other features. The current green roof data collection architecture uses only host groups, hosts, applications, and items, but other features can be implemented in the future.

For comprehensive information on zabbix terminology read [this documentation](https://www.zabbix.com/documentation/current/manual/definitions).

## Zabbix Host Groups
All Ohio University Green Roof related hosts and items belong to the host group, “OUGR Data Loggers”. Host groups can be easily changed or deleted in the host group configuration menu. The host group simply provides a method of encapsulating all green roof related content. Examples of other host groups include “Networking Devices”, “Zabbix Servers”, and “Virtual Machines.” These are some examples of Zabbix’ traditional uses as a network monitoring tool. 

Host groups can be created and edited by selecting the "create host group" button or an existing host group:

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration_host_groups.png]]

## Zabbix Hosts
Zabbix hosts are created to represent individual devices. Traditionally, a zabbix host may consist of a Linux server, or a virtual machine, but for this project, hosts are used to describe any data collecting device related to Ohio University’s green roof. Hosts can also be easily edited, enabled/ disabled, or deleted from the host configuration menu. The host configuration menu provides many options, but due to the data logging methods employed by the green roof devices (or hosts), these options are generally unnecessary. 

Hosts (data logging devices) can be created and edited in the configuration/hosts tab:

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration_hosts.png]]

## Zabbix Items
Zabbix provides a variety of methodology for item configuration. Items are the means by which data is loaded into the zabbix database. The majority of green roof device configuration will occur in the item configuration menu. Collecting data from green roof data loggers will only level a fraction of the offered item types. All Green roof related items should be configured to store history (all data points) for '365d' and trends (hourly average + min/max data) for '9125d'. 

Items (parameters) can be created and edited in the configuration/hosts/<host>/items tab:

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration_items.png]]

### Zabbix Trapper Items
To load historical/ pushed data, a Zabbix trapper item must be configured. Be sure to specify IP addresses data will be pushed from in the 'allowed hosts' field.

For more information, read this [documentation](https://www.zabbix.com/documentation/4.0/manual/config/items/itemtypes/trapper)

### Zabbix HTTP Items
Zabbix HTTP Items collect the HTTP response from a specified url (with included parameters). Be sure to specify the body type being requested along with the update interval, and to set 'History storage period' to 'Do not keep history'. The HTTP response will then be parsed by a Zabbix dependant item.

For more information, read this [documentation](https://www.zabbix.com/documentation/4.0/manual/config/items/itemtypes/http)

### Zabbix Dependant Items
Zabbix dependant items will parse Zabbix HTTP item response data. To parse the HTTP response, use the preprocessing tab in the item's configuration menu to select the specific parameter(in JQuery) from the JSON data.

For more information, read this [documentation](https://www.zabbix.com/documentation/4.0/manual/config/items/itemtypes/dependent_items)

## Zabbix Graphs
To create and edit zabbix graphs, access a host from the hosts configuration menu then navigate to "graphs"

To graph items with unrelated Y axes, specify the "Y axis side" when selecting graph items

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration_graphs.png]]
 

# Administration
Users can be easily created and edited in the administration/users menu. Only super users can edit users.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_configuration_users.png]]