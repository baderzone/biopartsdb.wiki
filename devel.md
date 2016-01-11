## General guidelines
BioPartsDB is written entirely on top of [RubyOnRails](http://rubyonrails.org) (RoR); the software follows 
as strictly as possible RoR design patterns and conventions, in order to facilitate community development.
Users familiar with the framework should be able to easily modify the software. 

For each module (e.g. PCR), you will find:
* a database table to store data
* a controller to handle the business logic of the module
* several html templates. BioPartsDB uses bootstrap by default, but any front-end HTML framework will work.

The authentication system is handle by Google OpenID provider, while user roles and permissions are implemented 
using the Ruby [CanCan](https://github.com/ryanb/cancan) module. 

## Database structure
The database is design and maintained using the RoR migration system; we strongly recommend to use migrations to
create, edit, destroy database tables instead of custom SQL query.

BioPartsDB uses a systematic structure to describe experiments. For each experiment, there is a main table storing 
experiments information, and a table to store the product of the experiment. For example, for sPCR, there is a sPCR
table to store experiment information, and an sPCRProduct table to store information about PCR products. 
Plates are organised hierarchically; the system has a table to keep track of plate information (e.g. name), and an associate PlateWell table to keep track of the content of each well. 

Following this pattern, it easy to extend the software to implement different type of experiments.

## Example removing the white-blue screening step
