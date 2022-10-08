# Dataness Generated Code

When generating code with Dataness, all entity types are generated in three layers. BaseX, BaseEntityX and EntityX. This is done to separate the generated code from your own additions to the generated code, and to allow for common code to be reused between the different entities.
In this guide I'll be using a simple users table to generate the code.

This means that for instance the BusinessLogic service classes will be generated like this:
 - **BaseService**, this is the base class of all services
   - **BaseUserService**, this class contains all the generated code for my user service.
     - **UserService**, this is the class we'll be working with in our code, it's only generated first time we run the generator, so here you can add your own code.

And the same goes for most of the generated code.

## DataAccess Classes

In the DataAccess layer, Dataness generates two entity types, DbModels and Repositories.
DbModels are used to transfer data to and from the database, and Repositories contains the methods we use to interact with the database, based on the methods defined in the .dane files.

### DbModels

The generated DbModels are used when transferring data between the DataAccess and BusinessLogic layer, therefore these objects are pretty simple, they contain a property for each DB column with get and set functionality, but most use of these are wrapped in the generated code, so you'll most likely now have to use these very much in your own code.

### Repositories

The repositories contains the methods that interact with the database, these are meant to be used from the service layer. 
In the Users.dane file, we have defined a few methods, in the BaseUserRepositories, these are generated like this:
```c#
public IList<TModel> GetAllUsers()
{
	return ExecuteReader("SELECT * FROM Users", parameters =>
	{
		
	}, CreateModelFromDb, "readonly");
}
public TModel? GetByUsername(string username)
{
	return ExecuteReader("SELECT * FROM Users where Username = @username", parameters =>
	{
		parameters.AddWithValue("@username", username);
	}, CreateModelFromDb, "readonly").FirstOrDefault();
}
```

Now to use one of these methods from our UserService, one can simply do this:
```c#
var results = Repository.GetAllUsers();
```

## BusinessLogic Classes

### Items

### ItemCollections

### Factories

### Services

### Validators