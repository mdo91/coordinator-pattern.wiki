_Welcome to the coordinator-pattern wiki!_

**The following figure illustrates the architecture of coordinator pattern:**



<img src="https://raw.githubusercontent.com/mdo91/coordinator-pattern/main/Resources/coordinator%20pattern.png" width="450" alt="App Screenshot 1">


coordinator pattern is a structural design pattern it can be implemented in order to organize the flow logic between view controllers. 

It consists of the following components:

1. **coordinator**: a protocol it defines all properties and methods that must be implemented by concrete coordinators, it has relationship properties, **children** and **router**. Moreover, it defines present and dismiss presentation methods. 

2. **concrete coordinator**: a class that implements coordinator protocol, it **knows** in which order to display concrete view controllers and **how** to create them

3. **router**: a protocol that it defines present and dismiss methods that concrete routers must implement in order to show or dismiss view controllers.

4. **concrete router**: it knows how to show or dismiss view controllers.However, it **does not know** which view controller to show or in which order the view controller that is being presented.Therefore, the **coordinator** tells the router which view controller to present next.

5. **concrete view controllers**: the typical **UIViewController**, they does not know about other view controllers. However, they delegate to coordinator whenever a transition action needed to be preformed. 

## When should we implement this pattern?

- If we want to decouple view controllers from one another.
- As a result, view controllers become much more reusable.
- if we want to create a new flow within our app, just creating a new coordinator is needed.

 

