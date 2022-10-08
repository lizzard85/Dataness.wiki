# Setting up
First step in using Dataness is to create a console app to use for generating your code.

Add a reference to these libraries:
- DMS.Dataness.dll 
- DMS.Dataness.Writers.dll
- DMS.Dataness.Templates.dll
- DMS.Dataness.Readers.Database.dll
- DMS.Templating

To Generate C# code, add a reference to these libraries:
- DMS.Dataness.Templates.CSharp.dll
- DMS.Dataness.Writers.CSharp.dll

For MsSql Support, add a reference to
- DMS.Dataness.Readers.Database.MsSql.dll

For MySql Support, add a reference to
- DMS.Dataness.Readers.Database.MySql.dll

Also install these packages from Nuget:

- [PluralizeService.Core](https://www.nuget.org/packages/PluralizeService.Core/1.2.21147.2)
- [MySql.Data](https://www.nuget.org/packages/MySql.Data/8.0.29) (If you're using MySql)
- [System.Data.SqlClient](https://www.nuget.org/packages/System.Data.SqlClient/4.8.3) (If you're using MsSql)

Dataness uses the project files from the DataAccess and BusinessLogic projects, so start by mapping paths for those.
```C#
string daPath = @"C:\Path\To\YourProject.DataAccess.csproj";
string blPath = @"C:\Path\To\YourProject.BusinessLogic.csproj";
```

Dataness will also need the path to where the .dane files are stored. More on .dane files later.
```C#
string danePath = @"C:\Path\To\YourProject\DaneTemplates";
```
In order to tell the generator that we'll be generating C# we need to create a CSharpTemplateProvider and a CSharpWriter as shown below.
```C#
CSharpTemplateProvider prov = new CSharpTemplateProvider();
var writer = new CSharpWriter(daPath, blPath, prov);
```
Also create the SchemaReader you wish to use
```C#
var sqlReader = new MySqlDbSchemaReader();
```
Now create the generator based on those instances, the C# Writer comes with most of the required providers, but you can exchange them if you need to, but for now just use this.
```C#
DatanessGenerator generator = new DatanessGenerator(writer, sqlReader, writer.Generator, writer, prov);
```
Now you can tell the generator to parse the .dane files, you can call .Parse multiple times if you need to parse files in different locations. (Note however this feature is experimental and might cause issues if you parse more than one folder at the moment.)
```C#
generator.Parse(xmlPath);
```
Last but not least, call .Generate() and the generator will now create the code for you.
```C#
generator.Generate();
```

# Generating
![dataness-console-output](https://user-images.githubusercontent.com/90036508/194731324-4f7f3f84-0fdc-4437-bbcb-3fb261ee728a.png)

When generating your code, the console provides some information about what the generator is doing. 
Firstly you can see what version of the generator you're running.
After this, you can see the list of .dane files the generator has found and parsed, and then the generator will show all the files it's generating, along with information about how each file was handled (Created, Overridden or Skipped)

Once the generator is done, it will end with a line with some stats about the generation, like this:
> Done - Processed 3 templates, generating 95 files with a total of 4.314 lines if code, in 2.572 ms.

# Auto update
![dataness-autoupdate](https://user-images.githubusercontent.com/90036508/194731490-f452cf1f-a5b8-4989-a9e7-03ce7b959998.png)

The generator comes with a simple implementation of an auto-update. When the generator runs, it will check to see if a new version is available and show the above message whenever that is the case.
It's then possible to download the .zip or .tar.gz file with the latest release.

The download will put the compressed file in a Downloads folder in the directory where your console is running from.
You'll then have to manually extract the archive and override the files for the generator when you wish to upgrade.

The generator only stops the generation when it notifies you of a new version once a day, unless a new version is released on the same day as a notification about an previous version was shown. Likewise the validator only checks if it's been at least 30 minutes since the last check, to not slow down the generator more than we need to.

In the future I hope to implement a complete auto-update feature where the new version is automatically extracted and the old files overridden.