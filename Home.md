<a name="top"></a>
# Geodata - v 1.x
Geodata provides a gazeteer based on geonames.org data hosted in a local sqlite3 database.  It supports wildcard searches, phonetic searches, and search by feature type from the 20M entry geoname.org database.

### Contents  
[Features](#features)  
[Overview](#overview)  
[Installation](#installation)    
[Geodata Usage](#geofinder)   
[Matching Guidelines](#match)   
[Notes](#notes)    
[Adding Missing Locations](#missing)  
[Reporting Issues](#issues)   
[Developers](#developers)   

<a name="features"></a>
## Features
* Rich global place name database from geonames.org optimized for Genealogy including cemeteries, historic locations, and religious locations.
* Provides latitude/longitude 
* Wildcard search of place database
* Phonetic search of place database
* Search of place database with feature type (e.g. cemeteries, churches)
* Ranks results based on closeness to search term   


<a name="installation"></a>
## Installation:

Prerequisites: Python 3.6 or higher  

1. If you are on Windows, you will first need to install Python. Download python from python.org.  Run install: Select the options to: 1) Install launcher for all users, 2) add Python to PATH  

1.  Windows/Mac: Bring up the Command Prompt (Windows) or Terminal (Mac) and type:   
  `pip3 install geodata --upgrade`  
1.  Linux: Bring up the Terminal and type:   
  `sudo pip3 install geodata --upgrade`    
1. Go to [geonames.org](https://download.geonames.org/export/dump/) and download the files below, unzip them and install in the specified folder.  Be sure to read and follow their usage requirements.  If you find their data useful, please consider a donation.  
*  allcountries.zip  
*  alternateNamesV2.txt (Be sure to get V2, not V1)  

<a name="geodata"></a>
## geodata Usage:

1. Run the example file:   
./Example.py   
This will build the local database and do some sample lookups.  

2. You should see something like this:  

> INFO geodata.DB._connect 71: DB /Users/user01/example/cache/geodata.db connected  
> INFO geodata.GeodataBuild.open_geodb 157: Geoname entries = 37,096  
>    Best match for 12 baker st, Manchester, , England:  
>  Manchester, Manchester, England, United Kingdom  Prefix=12 baker,  Score=21  
>
>    Best match for eddinburg,,scotland:  
>  Edinburgh, Edinburgh, Scotland, United Kingdom  Prefix= Score=18  
>
>    Best match for cant* cath*,england:  
>  Canterbury Cathedral, Kent, England, United Kingdom  Prefix= Score=-17  
>
>    Best match for d*,--feature=CSTL,--iso=GB:  
>  Deal Castle, Kent, England, United Kingdom  Prefix= Score=21  
>
>    Best match for cardiff, wales:  
>  Cardiff, Wales, United Kingdom  Prefix= Score=10  
>
>    Best match for carddif, scotland:  
>  Cardiff, Cardiff, Wales, United Kingdom  Prefix=scotland,  Score=36  
>
>    Best match for lindering, wales:  
>  Llandyrnog, Denbighshire, Wales, United Kingdom  Prefix= Score=48  
>
>    Best match for phoenix, england:  
> NO MATCH  

3. Review the documentation at [corb555.github.io/Geodata/](https://corb555.github.io/Geodata/)  
Start with the geodata.Geodata module 

<a name="match"></a>
## Matching Guidelines:  
* The ideal format for entries is a comma separated, hierarchical order in the format below, but this is not a requirement.  The following format will present the best matches.  If you are not getting an appropriate match try to add commas to create this format (even if items like county or state are just spaces:  
  1. Prefix, City, County, State/Province, Country 
* Parts of the hierarchy can be left blank  and Geodata will attempt to find the best match.  If there is no match, it will then try a wildcard search and then try a phonetic search to eliminate spelling errors. It will also attempt searches assuming the items are out of order. You can frequently improve your match by replacing Counties (which change frequently) with a blank.  For example, London,   ,England, United Kingdom.  
* Wildcards are supported.  You can use multiple * wildcard characters anywhere in the city name or other fields to help your search.  For example, "St Pauls, London, England" will not be found.  However, "St Paul*, London, England" will show a number of matches, including "St Paul's Cathedral".  Try adding wildcards and replacing the county and province and instead put 3 commas then country.  For example, "St Paul*,,,United Kingdom"  
* Prefix -  When a match occurs, the "Prefix" section contains unmatched portions.  It will be pre-pended to the match when the item is written out. E.g. 10 Downing St, London, England, United Kingdom, where 10 Downing St is the Prefix.  
* If there is a prefix in the match, carefully check that Geodata matched what you expected and that the prefix does not include the city.   If there is a misspelling in one of the locations terms, this may end up in the prefix.  You should correct the entry spelling to remove the prefix.  
* For the United Kingdom, the United Kingdom is the Country and, for example, England would be in the state/province hierarchy above.  Generally you can just enter Scotland or England, etc. without adding United Kingdom.  
* Geonames.org generally uses modern English names .   For example, you will need to use Florence, Italy - not Firenze.  Unfortunately this is not entirely consistent and you may need to use a local name.   
* You can add names in other languages by adding the language to the lang_dict.  
* All searches are case insensitive.    

<a name="notes"></a>
## Notes:
* This is untested software.   If you find a problem, please report an issue here:  
[Report Issue](https://github.com/corb555/Geodata/issues)  
* Read the usage terms at geonames.org and send them a contribution to help keep their amazing system going if you think their work is worthwhile.

<a name='missing'></a>
## Adding Missing Locations
* If a place is missing from this system, please verify if it is in geonames.org and add it to geonames in accordance with their usage guide.   You will need a geonames user id to do this.  To edit geonames:
  
1. Go to [http://www.geonames.org/2643743/london.html](http://www.geonames.org/2643743/london.html)
1. Click on the pinpoint icon - just to the right of the .rdf icon
1. in the search window at the top, type in the latitude and longitude of the item to add.
1. Right click on the location to add it.
1. The new location will be in the geonames.org download within a day or two. You will need to re-download the allcountries.txt file.

<a name='issues'></a>
## Reporting Issues  
If you see a problem or have an enhancement suggestion, please report the issue here by clicking on the New Issue button:  
[Report Issue](https://github.com/corb555/GeoFinder/issues)  

## Developers

Pull requests are welcome!   

[Top](#top) 
