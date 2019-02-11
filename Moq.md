# Moq - 

## Background: Unit Tests - ummm what are those?

### Unit Tests:
* Test part of your code (duh)
* Test **only** your code

### No:
* Database
* Filesystem
* Network (http)
* **How your code interacts with any of the above** (that's what integration tests are for!)

But my code connects with all these things and depends on them to run! How do i test it then?

Introducing - [Moq](https://github.com/moq/moq4) - this awesome c# library allows you to create mock services and control just about everything about that mock service.

#### [See sample service portal example here]()