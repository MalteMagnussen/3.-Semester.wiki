# Excercises for Week 39 - #6 Week - Flow 2 - 2019

## Tuesday 24-09

1. [Exercise - JavaScript Exercises - Period 2 Day-1](https://docs.google.com/document/d/1vl8J-PUiFIzUt6jCE9gGpiw5XvOW1L3FeouTiWemwt8/edit#heading=h.gjdgxs)
     * [Solution Part 1](https://github.com/MalteMagnussen/3.-Semester/blob/master/Week-39/01-tuesday-exercises/tuesday01/src/main/webapp/tuesday01.js) - Contains page 1-2.
          * [And the index.html](https://github.com/MalteMagnussen/3.-Semester/blob/master/Week-39/01-tuesday-exercises/tuesday01/src/main/webapp/index.html)
     * [Solution Part 2](https://github.com/MalteMagnussen/3.-Semester/blob/master/Week-39/01-tuesday-exercises/tuesday01/src/main/webapp/tuesday02.js) - Contains page 3-4.
     * [Solution Part 3](https://github.com/MalteMagnussen/3.-Semester/blob/master/Week-39/01-tuesday-exercises/code_simple_SPA-master/src/index.js) - Code Simple SPA - Page 5. 
     * [Solution Part 4](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-36/02-wednesday-exercises/ClosureCounter/src/main/webapp) - Closure Counter - Already did this in Week 36, so no clue why they asked us to do it again.....

## Wednesday 25-09

1. [Exercise - AJAX with fetch and DOM manipulation](https://docs.google.com/document/d/1_PkGqF-1MVt0sFDR90ARJlUhQ8DsyC4L12NI6E-iWMc/edit#)
     * [Solution Folder](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/02-wednesday-exercises) 

Try, each of the following scenarios.
Same user as above, but age = 2. Observe the response (and status code)
Same user as above, but name=”ib” Observe the response (and status code)
Same user as above, but gender =”mand” Observe the response (and status code)
Same user as above, but an illegal email.Observe the response (and status code)

Each of these give a different error response back as JSON. Name has to be longer than 2. Gender has to me "male" or "female". Email has to be valid format something@something.something. Age has to be between 3 and 99. 

## Thursday 26-09

1. [Exercise - Single Origin Policy, and CORS with Java and JAX-RS](https://docs.google.com/document/d/1fqWz2euCYbUoVDf6kzj8pnW5ktalJAzuqWCfFGdwrmI/edit)
     * [Solution Folder](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/03-thursday-exercises) 
2. Before you restart the server, monitor the request and responses sent to the server and explain how it’s possible to “break” Go back to the terminal-window that executes your json-server backend. Stop the server (CTRL-C) and start it again, this time using this command:
 npm run nocors
Test your SPA again, and explain the result.
     * Literally no difference when I tried this. I don't know what is supposed to happen.. 

3. Test the API, using POSTMAN. This should not cause any CORS-related problems, WHY?
     * I'm guessing it is because the server is hosted on my computer and I'm also testing from my computer. 
4. Does this work?, can you use the API, from your new “SPA-client”? If not explain why (the errors you get).
     * Access to fetch at 'http://localhost:8080/backendThursday/api/person' from origin 'http://localhost:3456' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.
5. monitor and explain the CORS-headers used in the communication between the two ends.
     * Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Origin, Accept, Content-Type
Access-Control-Allow-Methods: GET, POST, DELETE, PUT
Access-Control-Allow-Origin: *
Content-Length: 81
Content-Type: application/json
Date: Thu, 26 Sep 2019 12:53:40 GMT
These headers allow the traffic through the cors filter. If we didn't have the files in the cors folder, we couldn't communicate. 

[DEPLOYMENT API BACKEND](https://www.maltemagnussen.com/rest/api/person)

[SURGE DEPLOYMENT FRONTEND](http://maltemagnussen26.surge.sh/) - Contains ridiculous inputs because others have access to it. 


## Friday 27-09

1. [Exercise - JavaScript, DOM, AJAX, CORS and SVG](https://docs.google.com/document/d/1VMx1XdbnIbJ6ik98qPywGyrRiqbQuIM2u9DpJmXCnlk/edit#)
     * [Solution Project](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/04-friday-exercises/code_simple_SPA-master) 
     * [Proxy Backend](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/04-friday-exercises/countryProxy)
     * For the previous task it was possible to obtain data right from restcountries.eu via an AJAX call made from within your Browser (as sketched to the right). Use Chrome Developer tools to explain (with focus on the Same Origin Policy) why this is possible. 
          * Access-Control-Allow-Headers: Accept, X-Requested-With
          * Access-Control-Allow-Methods: GET
          * Access-Control-Allow-Origin: *
2. 
     * Explain about the Object Model, and why it’s (very) relevant for modern Web-development
     * Explain (using an example of your own choice) about JavaScript events, and Event Bubbling 
     * Elaborate on how JSON or XML supports communication between subsystems, even when the subsystems are implemented on diﬀerent platforms. 
     * Explain the topic AJAX and how it has changed the way modern web-applications are created 
     * Explain the Same Origin Policy (for AJAX), and different ways to work around it 

3. [Exercise - This exercise is meant for week 2 (JavaScript)](https://docs.google.com/document/d/19km0ZoaAX0k_stnYOWfAZPd4wXbTGMWhme1xZopj-PA/edit#heading=h.zdnvucvugnw)
     * [Solution](http://maltemagnussen26.surge.sh/)
     * [DEPLOYMENT API BACKEND](https://www.maltemagnussen.com/rest/api/person)
     * [Old project it is based on](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-38/02-wednesday-exercises/RESTwithJAXRS)

4. [Exercise - JavaScript, DOM, JSON, AJAX and JPA](https://docs.google.com/document/d/1n7WkTOltfLk42k5sBL0SbyomsZdbOGyTPkpJ0UU0a8s/edit)
     * [FrontEnd](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/04-friday-exercises/Friday03/code_simple_SPA-master)
     * [BackEnd](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-39/04-friday-exercises/fridaySQL)

### Documentation:

Endpoint: api/person

Error like: Status: 404, Message: "Errormessage".


a) 

GET by ID. 

api/person/{id}

You will get it like: {"fName":"Kurt","lName":"Wonnegut", phone:"12345678","id":0}

ERROR: 404	No person with provided id found


b) 

POST

Send it like: {"fName":"Kurt","lName":"Wonnegut", phone:"12345678"}

ERROR: 400, "First Name and/or Last Name is missing"

 
c) 

Get all. You will get it like:

{ 
  "all" :[
    {"fName":"Kurt","lName":"Wonnegut","phone":"12345678","id":0},
    {"fName":"Peter","lName":"Hansen","phone":"12345678","id":1}
  ] 
}


d) 

DELETE. api/person/{id}

You will get back:

"{\"status\": \"removed\"}"

ERROR: 400, "Could not delete, provided id does not exist"


e)

PUT. You will get back:

{"fName":"Kurt","lName":"Wonnegut", phone:"12345678","id":0}

ERROR: 400, "First Name and/or Last Name is missing"