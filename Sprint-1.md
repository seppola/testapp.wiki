## Sprint 1: "Show me what the weather is like in Tampere at the moment."
* 1,5 weeks in total, but first 5 days only 2-3 hrs a day/night.
* Not really the functionality asked in the assignment, but testing the api and showing results
* No db yet, no front-end coding or cljs, just a little piece of backend with some xml solving.  

I wanted to learn to:
* Get into coding with Clojure
* Learn about Ring, handlers, compojure etc
* Learn to tackle xml
* Install nginx, configure upstart, configure proxy from 8080 to 80
* Deploy the app by using uberjar

###Results
* Results can be seen here: 
http://185.26.48.193/

* The repo can be cloned from here [https://github.com/seppola/testapp](https://github.com/seppola/testapp)

### Structure
**core.clj** 

* starts the server and forms the page of the site. It was suppose to use an atom to store commandline argument as the apikey from the user (for the wunderground api), but I wasn't able to get it to work. Eventually I guess one should store the apikey to db. 
* **getcountry** takes city (such as "Tampere") as argument and forms country out of it. This was probably stupid but I thought that the frontend would just pass city to the backend. 
* **weather** calls xmlstuff to create url for an observation of certain country and city and apikey.

**xmlstuff.clj**
 
* has functions that get the xml-data from the api and parse it and give back current weather conditions. 
* **create-url** takes apikey, country and city as arguments and forms an url to fetch the data
* **dataa** fetches the xml data from the api and parses it
* **currento** makes a zipper out of parsed data structure and navigates the tree to current_conditions tag
* finally, **getweather** is the function that returns weather conditions, i.e. : weather tag to the core.xlj:s weather-function.

###Problems/Challenges: 
* **Xml/zipper**: Can it really be this difficult to get data out of xml? I must have done something wrong (see xmlstuff.clj and functions currento and getweather) - but for the life of me couldn't figure out how to get certain data pieces like : weather (which corresponds to < weather > </ weather > ) as simple as you can do with json.  I retrieved the whole xml, parsed it into a clojure structure and then used zipper to get to current_observation and finally to the weather. 
* **Getting apikey from commandline and usign it**  I wanted the user to have to give apikey as a commandline argument and then use that apikey throughout the application. I tried all bunch of things and finally thought I had it by using an atom that the main updates with the key (see core.clj, line )
    
   `(def apikey (atom {}))`

    `(defn -main [& args] 
    (swap! apikey conj {:apikey args}))
`
This works in repl, but when I run the whole program I get an NullPointer exception from xmlstuff. It seems that somehow the function calls are made with an empty key and thus the data sequence is empty. That causes, I guess, NullPointer Exception when the zipper tries to do zip/down zip/right etc. I just don't understand why this works in repl. I even printed out the value of @apikey at different stages, but didn't find the error. 

### What I learned/did
* Did a videocast course on web development with Clojure
* Tested Mongodb, watched a bunch of conference presentations and tutorials on MongoDB and learned (very little) to use it.
* Read about Monger and tried to use it a bit in core.clj. 
* Read bunch of blog posts and tutorials on noir and luminus and wondered what framework, if any, should I use.  
* Learned about clojure projects, about the basic structure
* Studied Mongo (eventhough didin't write those functions yet)
* Learned about Clojure commandline tools, atoms, xml/zip, compojure, ring. The xml/zip part took more than a day, for some reason I found that quite difficult.
* Learned how to deploy clojure program via compiling it to a .jar-file with uberjar

### What I wanted to do, but didin't
* Didin't get into unit tests or testing at all in a constructive way
* Didin't start a CI with Capistrano (I de-prioritized it on purpose as I noticed this is taking much more time that I thought)
* Didn't get to the part with MongoDB yet