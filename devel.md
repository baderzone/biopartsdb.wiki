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
Some synthesis workflows do not require white-blue screening. BioPartsDB can be easily customized in three steps.
The trick requires just few edits on the transformantion report view and the pick colonies screen.

### Database
The transformation table contains three fields, `white_count, blue_count, light_blue_count` to store the number
of each type of transformants. We are gonna use just the white_count field to keep track of the number of colonies;
since we do not do any white-blue selection, the `blue_count, light_blue_count` fields are set to zero.
It is clear at this point that the database structure has not changed.

### Controllers
We do not require any changes in the controllers. BioPartsDB only stores counts for each transformants, so the logic
remain the same.

### Views
We need to change two views to reflect the fact that we are gonna store everything in the white_count field.
To do that, we first remove the following lines from the app/views/transformations/edit.html.erb file.

```
				<%= f.input :blue_count %>
				<%= f.input :light_blue_count %>
```
In this way the user can only report the total number of colonies.

Successively, we remove the following lines from biopartsdb/app/views/clonings/new.html.erb.
```
						<td><%= select_tag "transformations[#{t.id}[blue]]", options_for_select((0..t.blue_count).each {|n| [n,n]}) %></td>
						<td><%= select_tag "transformations[#{t.id}[light_blue]]", options_for_select((0..t.light_blue_count).each {|n| [n,n]}) %></td>
```