# Excercises for Week 44 - #10 Week - Flow 3 - 2019

[Exercise Overview](https://dat3-2019fall.netlify.com/Flow-3/week2/SP6/)


[Main Folder with all Exercise Solutions](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44)

## Monday 28-10
### Exercise 01
1. [ES6 and React functional Components and props](https://docs.google.com/document/d/17iG0I2cpgdfmOIW9J-L8kNaO47DILFIzEc9Yi8yW6-o/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/00-monday-exercises/demo1)

## Tuesday 29-10
### Exercise 01
1. [State and Events with React](https://docs.google.com/document/d/1rE6hdpT_NPC_Hbxlo0nRYJwde_fQDGOiSjauKGYWcdU/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/01-tuesday-exercises/demo1)
### Exercise 02
2. [List and Keys](https://docs.google.com/document/d/1VlfZly4e6ZnCWJrv1LYhSDQMnBZn3NsyH7VQNLxCOME/edit#heading=h.hnvt8uwl2yk7)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/01-tuesday-exercises/ListsAndKeys)

#### Questions:
_Answer the following questions, before you continue (questions we will ask during the examination)_
1. What is the purpose of the key value, which must be given to individual rows in a react-list
     * It is to help the virtual DOM identify the nodes when we make changes to a table or list. So it knows what to change, so we don't re-render the entire list or table every time we make a change.
2. It's recommended to use a unique value from your data if available (like an ID). How do you get a unique value in a map callback, for data without a unique id?
     * You use the index. It is not recommended, though. Use an id instead. 
     * `{names.map((p, index) => ( <WelcomePerson person={p} key={index} /> ))}`

3. What is the difference(s) between state and props?
     * Props is what you pass as parameters to components. 
     * State is the window. If you wanna change something in the window, you also change the state. When you change the state, then React re-renders the dom nodes that have changed. So every variable that could change dynamically, has to be like so: `const [getter, setter] = useState(initialValue);`
4. For which scenarios would you use props, and for which would you use state?
     * You use props when you wanna pass a variable to a component.
     * You use state when you have a variable that can change dynamically on the page.
5. Where is the only place you can set state directly as in:  this.state = {name: "Peter"};
     * in the `useState(HERE YOU CAN SET IT DIRECTLY);` As the inital value
6. How must you set state all other places?
     * `const [getter, setter] = useState(initialValue);`
          - Then you use the setter 

## Wednesday 30-10
### Exercise 01
1. [Forms and Controlled Components](https://docs.google.com/document/d/1rEaU8ObqoxHF3vt_fIsTfEb3yLRnVF8fCWobJJ9c2wo/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/02-wednesday-exercises/FormsAndControlledComponents)

#### Questions

_Answer the following questions before you continue (questions we will ask during the examination)_

1. In a Controlled Component React state is made the "Single source of truth", so how:
     * Do we ensure that input controls like text, textarea or select always presents the value found in the components state?
          - We have a `value={element.variable}` on the input tag. 
     * Do we ensure that a controls state, always matches the value found in an input control?
          - We make sure to have a onChange event handler that sets the value on the parent element every time the input changes.  
2. What is the purpose of doing event.preventDefault() in an event handler?
     - So it doesn't submit the form and reloads the page. 
3. What would be the effect of NOT doing event.preventDefault in a submit handler
     - It would reload the page and make a call to the server.
4. Why don't we want to submit the traditional way, in a single page application?
     - Because then it wouldn't be a single page application, now would it? It would make a call to the server and refresh the page. 
5. Explain in words what it takes to implement the "Controlled Component" pattern for a form
     - You need a useState const that is the single source of truth for the info.
     - You need a onChange event handler to always keep that state up to date with the user input. 

### Exercise 02
2. [Lifting State Up](https://docs.google.com/document/d/1NTzbbMP2gWJoE2lDhD8tqGYNzQB1qSRqxb4PAtajWpI/edit#)
     * [Solution Part One](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/02-wednesday-exercises/LiftingStateUp)
     * [Solution Part Two](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/02-wednesday-exercises/LiftingStateUpPartTwo)

#### Questions 
_Answer the following questions before you continue (questions we will ask during the examination)_
1. What is meant by the react term “Lifting State Up”?
     * Normally data only flows down through components from parent to child through props. But if you send a callback with the props, you can use that to change the state upwards. 
2. Where do you lift it up to?
     * Wherever the callback came from. The nearest parent usually, but it can go higher than that, if the callback it send down through many layers. 
3. Which way does React recommend data to flow: From sibling to sibling, from bottom to top or from top to bottom?
     * Always down. Through props. But sometimes you need to lift the state upwards. 
4. Lifting state up, involves a great deal of boilerplate code, what’s the benefit we get from doing “things” like this?
     * You can have a single source of truth in a parent element. 

## Thursday 31-10

### Exercise 01
1. [API Interaction using fetch](https://docs.google.com/document/d/1R7o42j_CJesnrCcNNRmIARK14ocDvMqodWDzzw6lDzg/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/03-thursday-exercises/react-crud-rest-exercise-master)

## Friday 01-11

### Exercise 01
1. [React, State and Fetch](https://docs.google.com/document/d/1AvT_g3dmCLP65Pw441KyDf4IeCYn-uhdUpcrvb92jyI/edit)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/04-friday-exercises/ReactStateandFetch-master)

#### Questions

1. Describe the term Single Page Application and why it has become so popular for modern web-applications  
     * You only have a single .html page with a single `<div id="root"><div>` in the body. Then you insert ALL the rest with JavaScript. We use the framework React.  
2. Explain the “recommended” React way of passing data into Components (at the top, or at the bottom or..)  
     * You pass it through props. Usually through JSX elements. Like so: `<Welcome name="Malte"/>` Then you could get "Malte" through props.name  
3. Explain how JavaScript array methods, like filter, map and (reduce) can be used to generate dynamic HTML structures (tables, ul's etc.)   
     * If you have an array of names `const names = ["Malte", "Camilla", "Rúni", "Asger"]`, you want out in a list, you can do like so: `<ul> { names.map(name => (<li>{name}</li>)} </ul>`. Very simple example, but I hope it makes sense. 
4. Explain about the Observer pattern, and where you have used it, both with Java and JavaScript.  
     * The observer pattern is a software design pattern in which an object, called the subject, maintains a list of its dependents, called observers, and notifies them automatically of any state changes, usually by calling one of their methods. In JavaScript we implement this through useState objects that is sent as props to Components. 
