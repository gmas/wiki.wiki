### Data Context Interaction (DCI)
## Context
* the Context is the environment for which Data objects execute their Roles
* the goal of the Context is to connect Roles (what the system _does_) to Data objects(what the system _is_)
* Context is defined as a class, Instantiating and calling that class is known as _triggerring_
* Context should expose the Actors for which it is enabling
* a Data object will usually only play one Role at a time in a Context
* there should only be one Context per use case (not user story)
* it is acceptable to inject multiple Roles into an object within a given Context

## Data
* Data object interfaces should be slim and capture only domain properties, without operations unique to a particular scenario (Lean Architecture)
* should only consist of persistence-level methods, never _how_ the persisted data is used

## with Rails
* trigger Contexts within the Controller