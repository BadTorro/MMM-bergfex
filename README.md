# MMM-bergfex
Displays snow reports from Bergfex. The `country` setting selects the country page and matching Bergfex domain.

<img src="screenshot.png" width="50%" alt="Bergfex snow reports">

### Download and Installation 

To use this module, clone this repository to your __modules__ folder of your MagicMirror: `git clone https://github.com/BadTorro/MMM-bergfex.git`

Go to `MMM-bergfex` module directory and run `npm install`. 


### Configuration

The module needs the default configuration block in your config.js to work.

See following example configuration: 

```
{
	module: 'MMM-bergfex',
	position: 'top_right', 
	classes: 'small dimmed', 
	config: {
		updateInterval: 30*60*1000,
		animationSpeed: 0,
		header: 'bergfex.at Snow Report',
		skiareas: [
			'Hochkar',
			'Koralpe'
		],
		shortenArea: 20,
		cssClassRow: 'normal',
		cssClassHeader: 'bright',
		country: 'oesterreich',	
		showDate: false,
	}
},
```

The `country` setting supports Austria (`AT` or `oesterreich`), Switzerland (`CH` or `schweiz`), Germany (`DE` or `deutschland`), Italy (`IT` or `italien`), and France (`FR` or `frankreich`). Country codes and names are case-insensitive.

The following properties can be configured:

|Option|Description|Values|Default|
|---|---|---|---|
|updateInterval|The refresh interval in milliseconds.<br>**Example:** `updateInterval: 10000`|Number|`30*60*1000` (30 minutes)|
|animationSpeed|Animation speed in milliseconds when updates occur.<br>**Example:** `animationSpeed: 0`|Number|`0`|
|header|Text displayed above the report.<br>**Example:** `header: 'Snow Report'`|String|`'Bergfex.at'`|
|skiareas|Array of ski area names to display. Each name must exactly match a name on the selected Bergfex country page.|Array of strings|`['Hauser Kaibling / Schladming - Ski amade', 'Hochkar']`|
|shortenArea|Maximum number of characters displayed for each ski area name.<br>**Example:** `shortenArea: 20`|Number|`20`|
|cssClassHeader|CSS class for the table header (for example, `bright` or `normal`).<br>**Example:** `cssClassHeader: 'bright'`|String|`'xsmall bright'`|
|cssClassRow|CSS class for table rows.<br>**Example:** `cssClassRow: 'normal'`|String|`'xsmall'`|
|country|Country page and domain to fetch. Supports Austria (`AT` or `oesterreich`), Switzerland (`CH` or `schweiz`), Germany (`DE` or `deutschland`), Italy (`IT` or `italien`), and France (`FR` or `frankreich`).<br>**Example:** `country: 'DE'`|String|`'oesterreich'`|
|showDate|Whether to display the report update time.<br>**Example:** `showDate: true`|Boolean|`false`|