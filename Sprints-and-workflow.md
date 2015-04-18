## Sprint 1: "Show me what's the weather is like in Tampere at the moment. 
* Get into coding with Clojure
* Learn about Ring, handlers, compojure etc
* Learn to tackle xml
* Install nginx
* Deploy the app by using uberjar

###Result can be seen here: 
###Problems/Challenges: 
* **Xml/zipper**: Is it really this difficult (see xmlstuff.clj and functions currento and getweather) - I must have done this the wrong way but for the life of me couldn't figure out how to get certain data pieces like : weather (which corresponds to <weather></weather> as simple as you can do wit json. 
* **Getting apikey from commandline and usign it**  I wanted the user to have to give apikey as a commandline argument and then use that apikey throughout the application. I tried all bunch of things and finally thought I had it by using an atom that the main updates with the key (see core.clj, line )
    
   `(def apikey (atom {}))`

    `(defn -main [& args] 
    (swap! apikey conj {:apikey args}))
`