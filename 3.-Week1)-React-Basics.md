## Introduction to React
React is a Javascript library that is used to build user interfaces. It simplifies the way in which we make our user interface by allowing us to break it into smaller, reusable pieces called components. Another useful feature of React is that it allows us to easily write Javascript within traditional HTML markup by using a syntax called JSX. Have a look at their [page](https://reactjs.org/)

Here is a [video](https://www.youtube.com/watch?v=QFaFIcGhPoM&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=2) that explains the importance of react.

## Setup
We'll be using a tool called create-react-app to set up our React App locally.
```
npx create-react-app my-summer-project
cd my-summer-project
npm start
```
* If you want to read more head over [here](https://create-react-app.dev/docs/getting-started/)
* At this point, you should be able to see your app running at http://localhost:3000.
* Have a look at the folder structure [here](https://create-react-app.dev/docs/folder-structure/). This [video](https://www.youtube.com/watch?v=9VIiLJL0H4Y) will also explain the same.

## Resources
* React's [documentation](https://reactjs.org/docs/hello-world.html) is the best resource out there.
* [ReactJS Crash Course](https://www.youtube.com/watch?v=w7ejDZ8SWv8)
* [Complete React Playlist](https://www.youtube.com/playlist?list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3) 
This playlist covers all the basics of react. Watch videos 1-16, which will cover all the basics. It will come in handy when you need to learn about one of the specific concepts. 

## React Components
Components let us break our app into reusable chunks which makes it easier to keep our code cleaner. They are of two types:

* Function Components
```
function SayHello() {
  return <h1>Hello!</h1>;
}

//Or an equivalent ES6 Arrow Function
const SayHello = () => <h1>Hello!</h1>;
```
* Class components
```
class SayHello extends React.Component {
  render() {
    return <h1>Hello!</h1>;
  }
}
```
In these examples, all three components would give us the same intended result. The different features of using function vs class components will become evident as we progress.

## Props
Props (properties) are the input data that is passed into a component from its parent component. Props are read-only. They allow us to reuse the same component with different input data.

```
function SayHello(props) {
  return <h1>Hello {props.name}!</h1>;
}

/*
<SayHello name="Tory"/> would display "Hello Tory!" on our page.
*/
```
Read more on [Components and Props](https://reactjs.org/docs/components-and-props.html)

## State
A component can maintain some internal state or data. Whenever this state changes, the markup will be updated by re-invoking the render() method in a class component. In the example below, if the value of name is changed, our component would update to show the new value.
```
class SayHello extends React.Component {
  constructor(props) {
    super(props);
    this.state = { name: "Prince" };
  }
  render() {
    return <span>Hello {this.state.name}!</span>;
  }
}
```
* [State](https://www.youtube.com/watch?v=4ORZ1GmjaMc&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=10)
* [setState()](https://www.youtube.com/watch?v=uirRaVjRsf4&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=11)

## Event Handling
Your page could have several places where a user interacts with it. For example, submitting a form once a user enters their email and password and presses the Submit button. The components need to be able to handle these particular events. [Read more](https://reactjs.org/docs/handling-events.html)

## Concepts check list
Make sure you learn and understand all the concepts below.

* [JSX](https://reactjs.org/docs/introducing-jsx.html)
* [Components](https://reactjs.org/docs/components-and-props.html)
* [Props](https://www.youtube.com/watch?v=m7OWXtbiXX8)
* [State](https://www.youtube.com/watch?v=4ORZ1GmjaMc)
* [Lifecycle Methods](https://www.youtube.com/watch?v=qnN_FuFNq2g&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=22) (22,23,24)
* [Event Handling](https://reactjs.org/docs/handling-events.html)
* [Conditional Rendering](https://www.youtube.com/watch?v=7o5FPaVA9m0)
* [Functional vs Class components](https://www.youtube.com/watch?v=wwl6iH5D0LU)
* [useState](https://www.youtube.com/watch?v=O6P86uwfdR0&list=PLZlA0Gpn_vH8EtggFGERCwMY5u5hOjf-h&index=1)
* [useEffect](https://www.youtube.com/watch?v=0ZJgIjIuY7U&list=PLZlA0Gpn_vH8EtggFGERCwMY5u5hOjf-h&index=2)

## Demo
* Clone the repo and head over to the demo folder
* Run `npm install` to install all the dependencies
* Run `npm start` to run the demo
* Read and understand every file in src
* Play around and experiment

## Do not just watch, you should code along. We will be giving you a task soon so be prepared.



