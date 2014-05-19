* an owner is the component that sets the props of other components
* if a component X is created in component Y's render() method, it is said that X is owned by Y
* a component cannot mutate its props — they are always consistent with what its owner sets them to