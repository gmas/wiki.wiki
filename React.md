* an owner is the component that sets the props of other components
* if a component X is created in component Y's render() method, it is said that X is owned by Y
* a component cannot mutate its props — they are always consistent with what its owner sets them to

###Children
```
<Parent><Child /></Parent>
```
* Parent can read its children by accessing the special this.props.children prop. this.props.children is an opaque data structure: use the React.Children utilities to manipulate them
* Intuitively, <p>Paragraph 1</p> was removed. Instead, React will reconcile the DOM by changing the text content of the first child and destroying the last child. React reconciles according to the order of the children.