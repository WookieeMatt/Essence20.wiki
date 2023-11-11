As only Main has the release databases, there is some work that needs to be done when moving change between the two. 

# Main to Beta
1. Pack Databases (See Commands below)
2. Delete the _source folder under each book in the packs folder
3. Do a History Comparison, more than likely keeping the database changes from the Beta side. 
4. Unpack the Databases back into the Source Files. 
5. Delete the Database files. 

# Beta to Main
1. Pack Databases (See Commands below)
2. Delete the _source folder under each book in the packs folder
3. Do a History Comparison, more than likely keeping the database changes from the Beta side. 

## Pack Command List
``fvtt package pack -n "atsitems"``  
``fvtt package pack -n "sssitems"``
