# Excercises for Week 44 - #10 Week - Flow 3 - 2019

## Monday 28-10

1. [ES6 and React functional Components and props](https://docs.google.com/document/d/17iG0I2cpgdfmOIW9J-L8kNaO47DILFIzEc9Yi8yW6-o/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/00-monday-exercises/demo1)

## Tuesday 29-10

1. [State and Events with React](https://docs.google.com/document/d/1rE6hdpT_NPC_Hbxlo0nRYJwde_fQDGOiSjauKGYWcdU/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/01-tuesday-exercises/demo1)
2. [List and Keys](https://docs.google.com/document/d/1VlfZly4e6ZnCWJrv1LYhSDQMnBZn3NsyH7VQNLxCOME/edit#heading=h.hnvt8uwl2yk7)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/01-tuesday-exercises/ListsAndKeys)

### Questions:
**Answer the following questions, before you continue (questions we will ask during the examination)**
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

1. [Forms and Controlled Components](https://docs.google.com/document/d/1rEaU8ObqoxHF3vt_fIsTfEb3yLRnVF8fCWobJJ9c2wo/edit#)
     * [Solution](https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/02-wednesday-exercises/FormsAndControlledComponents)
2. [Lifting State Up](https://docs.google.com/document/d/1NTzbbMP2gWJoE2lDhD8tqGYNzQB1qSRqxb4PAtajWpI/edit#)
     * [Solution](TODO ADD LINK TO PROJECT FOLDER) - https://github.com/MalteMagnussen/3.-Semester/tree/master/Week-44/02-wednesday-exercises/[INSERT NAME]