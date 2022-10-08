# Intro

When generating code with Dataness, all entity types are generated in three layers. BaseX, BaseEntityX and EntityX. This is done to separate the generated code from your own additions to the generated code, and to allow for common code to be reused between the different entities.
In this guide I'll be using a simple users table as basis for the generated c# code.

This means that for instance the BusinessLogic service classes will be generated like this:
 - **BaseService**, this is the base class of all services
   - **BaseUserService**, this class contains all the generated code for my user service.
     - **UserService**, this is the class we'll be working with in our code, it's only generated first time we run the generator, so here you can add your own code.

And the same goes for most of the generated code. The important thing to remember is that anything that's named Base**Something** is a generated file, and these should not be altered, as any changes will be lost upon the next generation of code. In the example above with the Users table, any code you want to add, should be done in UserService, UserRepository, UserFactory, UserItem, UserItemCollection and so on.

In case of doubt, look at the top of the file, all files that are overridden, will have a comment like this at the top of the file:
```c#
/*
This file is auto generated.
Any changes will be overridden.
Generated at 07/10/2022 21.33.19 by HOSTNAME\Username
*/
```

# DataAccess Classes

In the DataAccess layer, Dataness generates two entity types, DbModels and Repositories.
DbModels are used to transfer data to and from the database, and Repositories contains the methods we use to interact with the database, based on the methods defined in the .dane files.

## DbModels

The generated DbModels are used when transferring data between the DataAccess and BusinessLogic layer, therefore these objects are pretty simple, they contain a property for each DB column with get and set functionality, but most use of these are wrapped in the generated code, so you'll most likely not have to use these very much in your own code.

## Repositories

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

Now these methods can be used from our [UserService](#services).

### Static Events
All repositories have several static events, these allow the services to listen for changes to the models.
For the UserRepository, this means we can do this:

```c#
UserRepository.OnUserCreated += UserRepository_OnUserCreated;
UserRepository.OnUserUpdated += UserRepository_OnUserUpdated;
UserRepository.OnUserDeleted += UserRepository_OnUserDeleted;
```

The services subscribe to these events to trigger their events, so the events in the repositories should only be used for implementing custom code in your service classes.

## DBFactory
This class is only generated once, it's used to to provide the connectionstring for the DataAccess code. By default it uses the `ConfigurationManager` to get the connectionstring from the Web/App.Config file, but you can change it, if you want to obtain the connectionstring from somewhere else. The method is called with the connection that was set in the .dane files, or "db" if no connection was specified in the template.

# BusinessLogic Classes

The BusinessLogic layer contains most of the generated code, for instance the Services, Items and Factories.

## Items

The Items are used to abstract the BusinessLogic layer from the DataAccess layer models.

For our user this means we end up with an item that looks like this:
```c#
public abstract class BaseUserItem : BaseItem, IUserReadOnly
{
	internal protected BaseUserDbModel? _backingModel;
	
	internal void SetBackingModel(BaseUserDbModel backingModel)
	{
		_backingModel = backingModel;
	}
	
	internal BaseUserDbModel? GetBackingModel()
	{
		return _backingModel;
	}
	
	public int ID
	{
		get
		{
			return _backingModel?.ID ?? default;
		}
	}
	public DateTime CreatedAt
	{
		get
		{
			return _backingModel?.CreatedAt ?? default;
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.CreatedAt = value;
			}
		}
	}
	public string Username
	{
		get
		{
			return _backingModel?.Username ?? default;
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.Username = value;
			}
		}
	}
	public string Password
	{
		get
		{
			return _backingModel?.Password ?? default;
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.Password = value;
			}
		}
	}
	public string LoginKey
	{
		get
		{
			return _backingModel?.LoginKey ?? default;
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.LoginKey = value;
			}
		}
	}
	public int? ParentUserID
	{
		get
		{
			return _backingModel?.ParentUserID ?? default;
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.ParentUserID = value;
			}
		}
	}
	public UserAccessLevel AccessLvl
	{
		get
		{
			return (UserAccessLevel)(_backingModel?.AccessLvl ?? default);
		}
		set
		{
			if (_backingModel != null)
			{
				_backingModel.AccessLvl = (int)value;
			}
		}
	}
	
	public bool IsLoaded
	{
		get {
			return _backingModel?.IsLoaded ?? false;
		}
	}
}
```

As you can see, the Item keeps a reference to a DbModel, this is used when updating or creating records.

In the [Services](#services) section we'll go further into the use of Items.

## ItemCollections

All methods that returns a range of records, for instance users, returns these as an ItemCollection.
This means that you can easily add methods specifically for use, on for instance a UserItemCollection, as this example shows

```c#
public class UserItemCollection : BaseUserItemCollection<UserItem, IExtendedUserReadOnly>
{
	public UserItemCollection WhereIsAdmin()
	{
		return WhereHasRole(UserAccessLevel.Admin);
	}

	public UserItemCollection WhereHasRole(UserAccessLevel level)
	{
		var users = new UserItemCollection();
		users.AddRange(this.Where(a => a.AccessLvl == level));
		return users;
	}
}
```

The above example allows me to easily filter the users in a collection, and reusing the functionality.
At the top of the hierarchy, the BaseItemCollection extends List<T>, where T is the Item used in the collection.

## Factories

Factories are used to convert DbModels to Items.
The Factory has a `CreateItem` method, which is used for this. Like with the DbModels, this is mostly used internally by the Service layer.

## Services

The Service layer is where all interaction with the generated code starts from your own code.
The services has a lot of build-in functionality to make CRUD operations easy, on top of the methods generated based on the .dane file. Using the CRUD operations requires a primary key to be set on the table.

### Loading a record

To load a record from our user table, all we need to do is this:

```c#
// Load user with id 42
UserItem user = UserService.Instance.LoadUser(42);

// Load user with id 43, but use cache, so return a read-only interface
IUserReadOnly user2 = UserService.Instance.LoadUserCached(42); 

//Clear user from cache:
UserService.Instance.FlushLoadUser(43);
```

For more info on the read-only interfaces used for cached objects, have a look [here](./Read-only-Interfaces).

### Create record
To create a record, use the Create method on the Service, on my `UserService`, this method is called `CreateUser`
This method uses a Action<UserItem> as the only parameter, this way you can set the properties you need to save, and then the create method calls this Action and thereafter saves the item to the database.

```c#
int userId = UserService.Instance.CreateUser(usr =>
{
	usr.Username = "Foo";
	usr.Password = "Bar";
	usr.AccessLvl = UserAccessLevel.User;
	usr.LoginKey = Guid.NewGuid().ToString();
	usr.ParentUserID = 43;
});
```

If the creation of the user is a success, the CreateUser method returns the id of the row.
Internally this method calls the [SaveUserItem](#save-item) method.

When an item is created, the values on the item is automatically validated by the [validation layer](#validators).

### Update record

Updating an item works pretty much the same way as creating a new item, only difference is that the primary key is also required to ensure the correct row is updated.

```c#
UserService.Instance.UpdateUser(42, usr =>
{
	usr.Password = "MyNewPassword";
	usr.LoginKey = Guid.NewGuid().ToString();
});
```
Like with the Create method, this also internally uses [SaveUserItem](#save-item) to save the data to the database. Which means that the updated values are automatically validated before saving.

### Save Item

This methods handles the saving and [validation](#validators) of records.
It can be used when an item has already been loaded, and changes made via the properties on the item, like so:

```c#
var user = UserService.Instance.LoadUser(42);
if (user != null)
{
	user.Password = "MyNewPassWord1234";
	UserService.Instance.SaveUserItem(user);
}
```

### Delete record

Deleting a record requires only the primary key of the row, like this:

```c#
UserService.Instance.DeleteUser(42);
```

### Static Events
All services have several static events, these allow your code to listen for changes to data.
For the UserService, this means we can do this:

```c#
UserService.OnUserCreated += UserService_OnUserCreated;
UserService.OnUserUpdated += UserService_OnUserUpdated;
UserService.OnUserDeleted += UserService_OnUserDeleted;

void UserService_OnUserCreated(int id)
{
	Console.WriteLine("Created with ID: " + id);
}

void UserService_OnUserUpdated(int id)
{
	Console.WriteLine("Updated with ID: " + id);
}

void UserService_OnUserDeleted(int id)
{
	Console.WriteLine("Deleted with ID: " + id);
}
```

### Methods from .dane files

The services also contains the methods added in the .dane file.

For instance adding this to a .dane file:

```xml
<entity name="User">
	<db table="Users" />
	<methods>
		<method name="GetAllUsers" returntype="list">
			<cache timeout="60" type="sliding"/>
			<query>
				SELECT * FROM Users
			</query>
		</method>
	</methods>
</entity>
```

Will mean you have a method generated in the `BaseUserService`, including a cached version as the method has the `<cache>` tag added:
```c#
public TItemCollection GetAllUsers()
{
	var results = Repository.GetAllUsers();
	if(results == null)
	{
		return new TItemCollection();
	}
	return Factory.CreateCollection(results);
}

public IReadOnlyCollection<TReadOnlyItem> GetAllUsersCached(bool flushCache = false)
{
	var cacheKey = new CacheKey("User", "GetAllUsers", new object[] {});
	if (flushCache)
	{
		CacheWrapper.Instance.Flush(cacheKey);
	}
	return CacheWrapper.Instance.Get(cacheKey, () => GetAllUsers(), CacheExpirationType.Sliding, TimeSpan.FromSeconds(60)).AsReadOnly();
}

public void FlushGetAllUsers()
{
	var cacheKey = new CacheKey("User", "GetAllUsers", new object[] { } );
	CacheWrapper.Instance.Flush(cacheKey);
}
```

The method can then be used like this:

```c#
UserItemCollection users = UserService.Instance.GetAllUsers();
```

## Validators

Dataness automatically generates validation based on the database structure, for instance if a varchar has a max length of 45 characters, a max length validation is added to the validation rules for that entity.

The auto generation of validation rules can be disabled in the [Dataness.cfg](./Dataness.cfg#automaticvalidationrules) if needed.

Furthermore you can add rules in the .dane file, or in the Validator class for the entity.

To add validation rules in the .dane file, add the `<validation>` tag to the entity you wish to validate.

```xml
<entity name="User">
	<db table="Users" />
	<validation>
		<required column="Username" />
		<maxlength column="Username" value="25" />
		<regex column="Username" value="^\w+$" />
	</validation>
</entity>
```

The generated file then combines the automatic rules, and the ones defined in the .dane file, and creates a BaseUserValidator like this:

```c#
public abstract class BaseUserValidator : Validator
{
	protected BaseUserValidator()
	{
		AddRule("Username", new RequiredValidationRule());
		AddRule("Username", new MaxLengthValidationRule(25));
		AddRule("Username", new RegexValidationRule(@"^\w+$"));
		AddRule("Password", new RequiredValidationRule());
		AddRule("Password", new MaxLengthValidationRule(32));
		AddRule("LoginKey", new RequiredValidationRule());
		AddRule("LoginKey", new MaxLengthValidationRule(32));
	}
}
```

If you wish to manually add validation rules in the code, this can be done like so:
```c#
public class UserValidator : BaseUserValidator
{
	public UserValidator() : base()
	{
		//TODO: Add extra/custom validation rules
		AddRule("LoginKey", new MaxLengthValidationRule(20));
	}
}
```

This will mean our LoginKey now has a max length of 20 characters.

When a validation rule fails to validate a column, the `SaveItem` method in the service throws a `ValidationException` which contains the rules that failed to validate.

```c#
try
{
	UserService.Instance.SaveUserItem(user);
}
catch (ValidationException ex)
{
	foreach (var error in ex.ValidationErrors)
	{
		Console.WriteLine($"{error.Column}: {error.ErrorMessage}");
	}
}
```

## Additional Classes

### ItemCollectionExtensions
This class adds an extension method for any IEnumerable collection that contains an Item generated by Dataness.
So for instance if we have a `List<UserItem>` we can convert this to a `UserItemCollection` like this:

```c#
List<UserItem> items = new List<UserItem>();
UserItemCollection userItems = items.ToCollection();
```

The generation of these extension methods can be disabled in the config file, for more info have a look in the [Dataness.cfg wiki](./Dataness.cfg)

### Caching implementation

Dataness comes with support for generating cached methods. Be default this is done by using the build-in MemoryCache from .Net, but this can easily be changed if you prefer another type of caching.

#### CacheWrapper
First time running the generator, this file will be generated in the BusinessLogic/Caching directory, this class is not overridden once it exists, and therefore it can be changed if you wish to change the caching implementation. The class looks like this:

```c#
internal class CacheWrapper
{
	private static ICache _instance;
	internal static ICache Instance
	{
		get { return _instance; }
	}

	static CacheWrapper()
	{
		_instance = new CacheImplementation();
	}
}
```

The generated code uses this class when interacting with the cache, via the `CacheWrapper.Instance` property. As you can see, the default instance is an instance of [CacheImplementation](#cacheimplementation). So if another cache is needed, create a class that implements the [ICache interface](#icache-interface) and create an instance of that in the static constructor instead of CacheImplementation.

#### ICache interface

```c#
internal interface ICache
{
	T Get<T>(CacheKey key, Func<T> valueProvider, CacheExpirationType expirationType, TimeSpan? expiration);
	void Flush(CacheKey key);
	void Flush(IEnumerable<CacheKey> keys);
	void Flush(string entityName);
	void Flush(string entityName, string methodName);
}
```

#### CacheImplementation

This is the default cache implementation, it implements the ICache interface and uses the .Net MemoryCache to facilitate caching.

#### CacheKey

This class is used to generate a key for the cache. The CacheKey contains info about the Entity, methodname and parameters for a service method, this means it's able to flush caches based on a partial key.
As an example, lets say we've used UserService.Instance.LoadUserCached to load a bunch of Users, like this:

```c#
UserService.Instance.LoadUserCached(42);
UserService.Instance.LoadUserCached(43);
UserService.Instance.LoadUserCached(44);
```

And now we want to clear the cache. Well the cache will now have keys like "User_LoadUser_42", "User_LoadUser_43" and so on, which typically would mean we need to clear each user one by one, like this: 

```c#
UserService.Instance.FlushLoadUser(42);
UserService.Instance.FlushLoadUser(43);
UserService.Instance.FlushLoadUser(44);
```

With the use of the CacheKey class we can instead do this from a Service class:

```c#
public void FlushAllUsers()
{
	CacheWrapper.Instance.Flush("User", "LoadUser");
}
```

#### CacheKeyStorage
This class is used to store the CacheKeys, it's only used internally by the generated code, should not be used by non-generated code.