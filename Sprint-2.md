## Sprint 2: "Store weather info observations in database"

In this sprint I want to
* Learn more about Mongo
* Learn how to handle time series data in Mongo
* Learn to use Monger

### About MongoDB  & Monger
in main
* establish connection to "weatherobs"

in dbs.clj
* use collections "Tampere", "London", "Durham"
* As an example, one observation in collection is:
 
	`{:weather "mostly cloudy"`
	`:temperature 8.6`
	`:wind 9.7}`

* In xml, these correspond to `<current_observation>`'s children:
 	 
    `<weather> Clear</weather> `

    `<temp_c>8.6</temp_c>`

    `<wind_kph>9.7</wind_kph>`
