## Sprint 2: "Store weather info observations in database"

In this sprint I want to
* Learn more about Mongo
* Learn how to handle time series data in Mongo
* Learn to use Monger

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

### Functions for Mongo
* In core.clj we call dbs.clj's storedb

`(defn getconditions [date city apikey]`

`(if (empty? (dbs/getobs date city))`
`(dbs/storeobs date city (weather city apikey))`

`(dbs/getobs date city)))`


