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
The idea is that we do not need to store the number of white, blue, and light blue colonies but just the total
number of colonies in our plate. To do that, we will store this info in the white_count field and we set the others
to zero. Finally, we update the views to use only the white_count as the number of grown colonies.

### Database
The database structure has not changed; we just set to zero the blue and light_blue fields.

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
In this way, the user can only report the total number of colonies, which will be stored in white_count.

Successively, we remove the following lines from biopartsdb/app/views/clonings/new.html.erb.
```
<td><%= select_tag "transformations[#{t.id}[blue]]", options_for_select((0..t.blue_count).each {|n| [n,n]}) %></td>
<td><%= select_tag "transformations[#{t.id}[light_blue]]", options_for_select((0..t.light_blue_count).each {|n| [n,n]}) %></td>
```

In this way, the user can pick at most the number of colonies stored in the white_count fields, which at this point is total number of colonies from the transformation step.