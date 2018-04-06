#Once and Only Once
 
## Description of Standard:
This standard describes the practice of Once and Only Once.  This practice states that all knowledge should be written once, and never more than once.  This applies to code, comments, documentation, ect.  
 
## Scope:
All application development by, or for, The Dow Chemical Company.
 
### Code
Keep business logic and and access code separate from the component code so that it can be reused if need. If your application doesn't use a backend api it is fine to have your business logic within the same project, but it should never be exclusively inside of each component.  Create service classes, data models, ect to work with the data.  Don't ever have your component directly call another api, but have an api service make the call.  This way the same data can be used across multiple components and won't be tightly coupled with the component.

Use Component Based Architecture and break down each piece of your program into independent micro-systems.

### Code Shared Across Projects

### Creating an Api
 


## Justification of Standard:
This standard is extremely important to improve our operational excellence and the speed and agility at which we can deliver projects.  It is also critical to developing applications that can be easily maintained and upgraded.
 