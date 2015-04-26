## Sprint 2: "Store weather info observations in database"

In this sprint I want to
* Learn more about Mongo
* Learn how to handle time series data in Mongo
* Learn to use Monger
* Learn to write a little clojurescript front that gets the users input and then retrieves data based on his/her actions depending what the user wants to see. 

### About MongoDB  & Monger
In main
* Establish connection to "weatherobs"

In dbs.clj
* Use collections "Tampere", "London", "Durham"
* As an example, one observation in collection is:
 
	`{:weather "mostly cloudy" :temperature 8.6 :wind 9.7}`

* In xml, these correspond to `<current_observation>`'s children:
 	 
    `<weather> Clear</weather> `

    `<temp_c>8.6</temp_c>`

    `<wind_kph>9.7</wind_kph>`

* In forecast, these don't exist, so we want to get fcttext_metric instead. 

### Functions for Mongo
* In core.clj we call dbs.clj's getobs and storeobs that store an observation for a particular date, if there is not yet a stored record of that observation (for that day & city)

`(defn getconditions [date city apikey]`

`(if (empty? (dbs/getobs date city))`

`(dbs/storeobs date city (weather city apikey))`

`(dbs/getobs date city)))`


* In xmlstuff.clj we try to get the observations by parsing the xml (with no luck) with `(defn getweathernow [country city apikey])` and `(defn getweatherfuture [country city apikey date]` 

* So, still to-do is somehow tame the xml parsing. 
*  History-api should also be used. 


