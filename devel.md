## General guidelines
BioPartsDB is written entirely on top of [RubyOnRails](http://rubyonrails.org); the software follows 
as strictly as possible RoR design patterns and conventions, in order to facilitate community development.
Users familiar with the framework should be able to easily modify the software. 

For each module (e.g. PCR), you will find:
* a database table to store data
* a controller to handle the business logic of the module
* several html templates. BioPartsDB uses bootstrap by default, but any front-end HTML framework will work.

The authentication system is handle by Google OpenID provider, while user roles and permissions are implemented 
using the Ruby [CanCan](https://github.com/ryanb/cancan) module. 

## Database structure
