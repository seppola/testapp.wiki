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
This works in repl, but when I run the whole program I get an NullPointer exception from xmlstuff. It seems that somehow the function calls are made with an empty key and thus the data sequence is empty. That causes, I guess, NullPointer Exception when the zipper tries to do zip/down zip/right etc. I just don't understand why this works in repl. I even printed out the value of @apikey at different stages, but didn't find the error. 