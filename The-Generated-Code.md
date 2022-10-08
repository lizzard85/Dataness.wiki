# Dataness Generated Code

When generating code with Dataness, all entity types are generated in three layers. BaseX, BaseEntityX and EntityX. This is done to seperate the generated code from your own additions to the generated code, and to allow for common code to be reused between the different entities.
In this guide I'll be using a simple users table to generate the code.

This means that for instance the BusinessLogic service classes will be generated like this:
 - **BaseService**, this is the base class of all services
   - **BaseUserService**, this class contains all the generated code for my user service.
     - **UserService**, this is the class we'll be working with in our code, it's only generated first time we run the generator, so here you can add your own code.

And the same goes for most of the generated code.

## DataAccess Classes



### DbModels

### Repositories

## BusinessLogic Classes

### Items

### ItemCollections

### Factories

### Services

### Validators