# Modules

## Summary
In this directory will be collections of microservices that'll run independently to take load off of the API. These microservices are called "modules". Modules do not need to be on the same network as the main API or same machine but just make sure that they can access the proper modules or resources they need like the Manticore Search database.


## Framework
There is a custom framework located in the framework directory of this project. This is to simplify creating custom modules and for accessibility. You do NOT need to use the framework for making modules. Currently the 2 available framework supports HTTP servers and querying the Manticore Search database.

## Example Module

```go

```