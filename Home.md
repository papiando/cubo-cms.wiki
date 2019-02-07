# Cubo CMS

**Cubo CMS** was built to simplify content management of websites, while natively supporting the latest versions of PHP and Bootstrap, and automatically integrate metadata generation.

**Cubo CMS** is built upon a Model-View-Controller framework, allowing the flexibility to expand with models, views, controllers, or add-ons (modules, plugins, languages, templates). Also important to note that images and other media documents can be uploaded into a database.

# Basic Model

The **Cubo CMS** framework is built on several models, of which the generic ones are listed below:

| Generic Model | Purpose                                                           |
|---------------|-------------------------------------------------------------------|
| Article       | An article contains the body of most common web pages             |
| Contact       | A contact contains information about a person                     |
| File          | A file contains an actual document, which could be a media file   |

Other models can be derived from these generic models. An example of which is the _Image_ model, that holds an image. Files, and thus images as well, are mostly saved and retrieved from a database, not from the actual file system. Some models that are implemented by default are:

| Derived Model | Derived From | Purpose                                                                      |
|---------------|--------------|------------------------------------------------------------------------------|
| Dashboard     | Article      | A dashboard showing widgets to quickly display general information           |
| Document      | File         | A document which could be anything from a PDF or Word document to a ZIP file |
| Image         | File         | An image which can be stored in different formats (JPEG, PNG, GIF, etc.)     |

More models can be added, derived from a generic model. Examples of these are, for example, customers (derived from the _Contact_ model) or videos (derived from the _File_ model). These derived models share the same properties and methods with their parent model, but could have additional methods and properties defined.

Some additional models are available to support the framework. These are listed below:

| Supporting Model | Purpose                                                        |
|------------------|----------------------------------------------------------------|
| Menu Option      | An option displayed in a menu                                  |
| Template         | A template describes the structure of a web page               |
| Theme            | A theme styles the web page (e.g. colors, backgrounds, etc.)   |
| User             | A registered account with access to the web page               |

Additionally, **Cubo CMS** defines models that allow grouping objects. Some of these are listed below:

| Group Model      | Groups      | Purpose                    |
|------------------|-------------|----------------------------|
| Article Category | Article     | A group of articles        |
| Contact Group    | Contact     | A group of contacts        |
| Menu             | Menu Option | A group of menu options    |
| User Role        | User        | A group of users           |

These group models can be assigned to one or more objects, but each object typically is a member of just one group object.

There are many more models which are used, but these are the ones to focus on when starting to work with **Cubo CMS**.

It is important to understand what these models are for, as they describe the properties for each type object. For instance, an _Article_ can have a modification date, a publishing date, a title, and the article body, among many more properties. Whereas a _User_ does not have an article body, but does maintain the password, or the last login date.

To understand more about models, please visit the _Model_ page.


