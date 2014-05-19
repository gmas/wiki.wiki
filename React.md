* an owner is the component that sets the props of other components
* if a component X is created in component Y's render() method, it is said that X is owned by Y
* a component cannot mutate its props — they are always consistent with what its owner sets them to
* data flows from owner to owned component through props 
* This is effectively one-way data binding: owners bind their owned component's props to some value the owner has computed based on its props or state. Since this process happens recursively, data changes are automatically reflected everywhere they are used.

###Children
```
<Parent><Child /></Parent>
```
* Parent can read its children by accessing the special this.props.children prop. this.props.children is an opaque data structure: use the React.Children utilities to manipulate them

* When for example removing the second node from a list of children, React will reconcile the DOM by changing the text content of the first child and destroying the last child. React reconciles according to the order of the children.

### DOM
* To interact with the browser, you'll need a reference to a DOM node. Every mounted React component has a getDOMNode() function which you can call to get a reference to it.