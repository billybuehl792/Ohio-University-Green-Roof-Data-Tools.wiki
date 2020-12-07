# Overview
In order to collect historical and live data from the Purple Air, Kestrel, and CampbellSci sensors, a set of hybrid methodologies is deployed in zabbix. The same methodologies can also be used with future sensors.
To load historical data into zabbix, a series of hosts and items must first be configured. Each item was of the type “trapper” and allowed incoming data from the ip address of the machine creating the historical files. Because of Ohio University's security protocols, all historical data can only be pushed to the server from hosts within Ohio University’s network. Once historical data has been loaded, zabbix trapper items may be altered to collect live data.

## Installing zabbix-sender Utility on Local Machine
In order to push data to the zabbix server from a local machine (on Ohio University's network), the zabbix-sender must first be installed. To install the zabbix-sender on ubuntu, run the following commands:
```
$ wget https://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_5.0-1+focal_all.deb
$ sudo dpkg -i zabbix-release_5.0-1+focal_all.deb
$ sudo apt update
$ sudo apt install zabbix-sender
```
The zabbix-sender utility should now be installed. Run `which zabbix_sender` to check the installation.
For more information on installing the zabbix-sender visit [this page](https://tecadmin.net/how-to-install-zabbix-agent-on-ubuntu-20-04/).
## zabbix-sender requests
Alternatively, Zabbix trapper items can accept data in the form of HTTP requests
### Live data
```
{
	"request":"sender data",
	"data":[
		{
			"host":"<hostname>",
			"key":"trap",
			"value":"test value"
		}
	]
}
```
### Timestamped data
```
{
	"request":"sender data",
	"data":[
		{
			"host":"<hostname>",
			"key":"trap",
			"value":"test value",
			"clock":1516710794
		},
		{
			"host":"<hostname>",
			"key":"trap",
			"value":"test value",
			"clock":1516710795
		}
	],
	"clock":1516712029,
	"ns":873386094
}
```

## Using zabbix-sender
Once installed, using the zabbix-sender to push live or historical data to zabbix trapper items is very simple. The syntax used by the zabbix-sender for live data is as follows:
```
zabbix_sender -z server-ip [-p port] [-I sender-ip] -s zabbix-host -k zabbix-item-key -o value
```
For historical data, a .txt file with time stamped data must be used:

zabbix-sender command: 
```
zabbix_sender -z server-ip [-p port] [-I sender-ip] [-s zabbix-host] [-T] [-r] -i input-file
```

.txt file contents:
```
[zabbix-host] [zabbix-item-key] [epoch timestamp in seconds] [value]
```

For more information on using the zabbix sender, visit [this page](https://www.zabbix.com/documentation/4.2/manpages/zabbix_sender).


# Data Logger Methodology
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_collection.png]]

## Purple Air
### Parameters collected by Purple Air
* humidity - Humidity in %
* temperature - Temperature in F
* pressure - Pressure in Millibars
* pm1_0_atm - mass concentration particle sizes ~0.3um to ~1.0um for “atmospheric” particles
* pm2_5_atm - mass concentration particle sizes ~0.3um to ~2.5um for “atmospheric” particles
* pm10_atm - mass concentration particle sizes ~0.3um to ~10.0um for “atmospheric” particles
* p_0_3_um - aerodynamic diameter of >0.3 micrometer particle counts per deciliter of air
* p_0_5_um - aerodynamic diameter of >0.5 micrometer particle counts per deciliter of air
* p_1_0_um - aerodynamic diameter of >1.0 micrometer particle counts per deciliter of air
* p_2_5_um - aerodynamic diameter of >2.5 micrometer particle counts per deciliter of air
* p_5_0_um - aerodynamic diameter of >5.0 micrometer particle counts per deciliter of air
* p_10_0_um - aerodynamic diameter of >10.0 micrometer particle counts per deciliter of air
* rssi - WiFi strength in dbm

### Historical Data
All Purple Air historical data can be downloaded using Purple Air’s sensor data download tool. The tool provides four csv files (with all collected parameters inconveniently divided among the four) containing all (2 minute averages) data from the device’s deployment to the current time. The csv files can then be formatted using PurpleAir from the dataloggers module.

Contents of purple air historical data files (.csv columns):
```
A Primary:
created_at,entry_id,PM1.0_CF1_ug/m3,PM2.5_CF1_ug/m3,PM10.0_CF1_ug/m3,UptimeMinutes,RSSI_dbm,Temperature_F,Humidity_%,PM2.5_ATM_ug/m3,
A Secondary:
created_at,entry_id,>=0.3um/dl,>=0.5um/dl,>1.0um/dl,>=2.5um/dl,>=5.0um/dl,>=10.0um/dl,PM1.0_ATM_ug/m3,PM10_ATM_ug/m3,
B Primary:
created_at,entry_id,PM1.0_CF1_ug/m3,PM2.5_CF1_ug/m3,PM10.0_CF1_ug/m3,UptimeMinutes,ADC,Pressure_hpa,IAQ,PM2.5_ATM_ug/m3,
B Secondary:
created_at,entry_id,>=0.3um/dl,>=0.5um/dl,>1.0um/dl,>=2.5um/dl,>=5.0um/dl,>=10.0um/dl,PM1.0_ATM_ug/m3,PM10_ATM_ug/m3,
```

To create a PurpleAir object and retrieve formatted historical data, use the following code:
```
from dataloggers import PurpleAir

p = PurpleAir(<purple air device id>)
purple_file = <purple air historical data file>
purple_data = p.get_data(purple_file)
```

The purple_data dictionary can then be formatted and written to a .txt file (or series of .txt files depending on the size of the historical data)
```
from dataloggers import write_txt
write_txt(purple_data)
``` 

The output (`data_history/{device name}_history_{n}.txt`) can then be pushed to zabbix with the zabbix-sender command line utility. (Note: A zabbix trapper item must be preconfigured to accept incoming zabbix-sender data. See [configuring zabbix](https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/wiki/Zabbix-UI-Configuration-and-Administration).

### Live Data
Live data from purple air loggers are first pushed to purple air's servers at [purpleair.com](https://www2.purpleair.com/), then retrieved via Zabbix. 
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/purple_collection.png]]

Capturing live data from purple air requires the configuration of at least two items: an HTTP agent item, and a dependant item. The HTTP agent will send a GET request to a specified url, then collect the page's contents. Ensure the item's update interval is set to 120s (Purple Air updates every 2 minutes), history storage is set to "do not keep history", and "convert to JSON" is checked. 

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_http_item_0.png]]
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_http_item_1.png]]
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_http_item_2.png]]

After the HTTP agent has been created, individual dependant items must also be configured to pull data from the HTTP agent response data.
If historical data was loaded into zabbix trapper items, the trapper items must be changed to dependant items to both keep loaded data and collect future live data. To create a dependant item, set the item's type to "dependant item", set the item's master item to the preconfigured HTTP item, and add a preprocessing step to select the specific JSON element from the HTTP agent's response content.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_dependant_0.png]]

To process the HTTP JSON response, use JQuery to select the desired parameter.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/zabbix_dependant_1.png]]

After dependant items have been created (or trapper items have been changed to dependant items), zabbix should be able to display all historical and live Purple Air data.

## Kestrel
### Parameters Collected by Kestrel
* Relative Humidity - Humidity in %
* Temperature - Temperature in C
* Dew Point - Temperature to which air must be cooled to become saturated with water vapor
* Heat Stress Index - Temperature measure which takes into account the relative humidity

### Historical Data
Because the Kestrel sensors have no way of retrieving live data, data can only be pushed manually by a data mule.
Once Kestrel historical data has been retrieved from the Kestrel device, it can be formatted and sent to zabbix using Kestrel from dataloggers. 

Kestrel .csv files come in the following format (header lines):
```
Device Name,         {  device name  }
Device Model,        { device model  }
Serial Number,       {     serial    }
FORMATTED DATE-TIME, {   parameter   }, {   parameter   }, {   parameter   }, {   parameter   }
YYYY-MM-DD HH:MM:SS, {parameter units}, {parameter units}, {parameter units}, {parameter units}
```

To create a Kestrel object and retrieve formatted historical data, use the following code:
```
from dataloggers import Kestrel

k = Kestrel(<kestrel name>)
kestrel_file = '<kestrel_file>'
kestrel_data = k.format_csv(kestrel_file)
```
Note: Datetime column may need to be properly formatted with Excel/ Google sheets: 
1. Select column A
2. Format > Number > Date Time

The kestrel_data dictionary can then be formatted and written to a .txt file (or series of .txt files depending on the size of the historical data)
```
from dataloggers import write_txt
write_txt(kestrel_data)
``` 

The output (`data_history/{device name}_history_{n}.txt`) can then be pushed to zabbix with the zabbix-sender command line utility. (Note: A zabbix trapper item must be preconfigured to accept incoming zabbix-sender data. See [configuring zabbix](https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/wiki/Zabbix-UI-Configuration-and-Administration).

## CampbellSci
### Historical Data
Custom CampbellSci historical data can be obtained from the CampbellSci CR1000X webserver or downloaded manually through the CampbellSci LoggerNet software. To access all historical data from the web server, use the following query: 
```
http://{ip of CampbellSci Device}/?command=dataquery&uri=dl:{data table}&format={query format: json, html}&mode=since-time&p1={YYYY-MM-DD}
```
For more information on the CampbellSci API/ web server visit this [page](https://help.campbellsci.com/crbasic/cr300/#Info/webserverapicommands1.htm?TocPath=CRBasic%2520Programming%257CWeb%2520Server%252FAPI%2520Commands%257C_____0).

Downloaded CampbellSci .dat files come in the following format (header lines):
```
Device Information row
Timestamp,  Record  , parameter_x, parameter_y, parameter_n
{ units }, { units }, {  units  }, {  units  }, {  units  }
```
To create a CampbellSci object and retrieve formatted historical data from the .dat file, use the following code:
```
from dataloggers import CampbellSci

c = CampbellSci(<device name>)
c_file = <campbell sci .dat file>
campbell_data = c.get_data(c_file)
```

The campbell_data dictionary can then be formatted and written to a .txt file (or series of .txt files depending on the size of the historical data)
```
from dataloggers import write_txt
write_txt(campbell_data)
``` 

The output (`data_history/{device name}_history_{n}.txt`) can then be pushed to zabbix with the zabbix-sender command line utility. (Note: A zabbix trapper item must be preconfigured to accept incoming zabbix-sender data. See [configuring zabbix](https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/wiki/Zabbix-UI-Configuration-and-Administration).

### Live Data
Live CR1000X data can be retrieved remotely from the CR1000X HTTP server.
[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/rosenthal_collection.png]]

Collecting live CampbellSci data functions the same as collecting live Purple Air data. After loading all historical data, a HTTP agent item can be created and trapper items can be changed to dependant items that process the master (HTTP) item response content.

To retrieve live JSON formatted data from the CampbellSci CR1000X issue a GET request or create an HTTP agent item for the following page:
```
http://{campbellSci device ip}/?command=dataquery&uri=dl:{campbellSci data table}&format=json&mode=most-recent
```