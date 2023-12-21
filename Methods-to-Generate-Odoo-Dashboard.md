# Dashboard by Odoo Standard View (Graph view, tree view, pivot view, calendar view, ...)
1. Install "board" module and push it into "depends" list in ```__manifest.py``` file of the target module
2. Create the record of view which define your type and data of chart like the picture below: 
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/6cf0f326-dc53-41cb-8f7a-40dda37f90f5" width="600" /> 

3. Create action of for this view: 
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/aef9d3b8-96ac-4525-98b5-5ae7f23531a9" width="600" /> 

4. Create Form view of model __"board"__ and embed your action created above into ```<action>``` tag like the picture below:

***Note:** You can embed any view you want (tree view of any models)

<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/37956baa-328a-456c-8d48-45969fd57aac" width="600" /> 

5. Connect the form view already generated with the menu. 
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/599807a9-8a94-4f2d-b6d6-9c4eca389a20" width="600" /> 

6. Finally, the finished view dashboard display as below:
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/d2aa28d8-7aff-4d1e-8efc-57aa5ebb93d6" width="800" /> 

***Note:** 
* We can leverage some attributes in <graph> and <field name="domain"... /> to filter and tailor the data as expectation, for example: filter lists of organization follow administration who are responsible to
* If you would like to allow user to move or switch the position of list charts on UI you need to find the video in list references to fix the error about "ID" of chart

### References:
[How To Create a Dashboard In Odoo
](https://www.youtube.com/watch?v=kfffu4Uzo10&t=609s)

[All attributes of graph views and other views in Odoo](https://www.odoo.com/documentation/16.0/developer/reference/backend/views.html#graph)

# Dashboard by Owl Framework
1. Create folder ```static/src/components``` to contain your owl template ```.xml``` and ```.js``` files in the target root module
2. Set up "assets" in ```__manifest.py__```:
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/4ed49c46-1b03-4bdf-b0c0-344648deaa52" width="600" /> 

3. Create templates (by Odoo Qweb-template) in ```.xml``` file
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/eb626c79-4bcb-4561-8ac8-12b5536e3961" width="600" /> 

4. In ```.js``` file we will set up all neccessary connection and method for our data to display it into UI:
 * ```setup() {}``` all attributes and some default events of your class and the orm method of owl.
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/2293c819-de41-46a9-bcff-78456e3e24c6)" width="800" /> 

 * Define some methods off class to use for drawing your chart (use chart.js library). Finally connect your class with the templates and registry the class as an action in odoo.

<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/37cd564a-e560-41d1-90d2-24d6f7a28b8b)" width="600" /> 
<br/>
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/76e6e902-68c7-41b3-bb94-452313b28d5f)" width="600" /> 
<br/>
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/25ad3f19-819c-411f-96a6-dd24b457c282)" width="600" /> 

5. Create a record of action in model```ir.actions.client``` and connect this action with the menu to display:
<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/68f65bc7-ece9-4302-9c76-2a101ed76239)" width="600" /> 

6. The final view will display like below:

***Note**: we can filter or tailor data on the query data stage by orm methods of owl

<image src="https://github.com/FUNiX-Tech/Portal/assets/128832701/57afa9bc-1710-4aec-850d-25850c6581f2)" width="800" /> 


### References:
[Vietnamese Practising Owl - 1](https://www.youtube.com/watch?v=YzKT06CrYaE)

[Vietnamese Practising Owl - 2](https://www.youtube.com/watch?v=D1IkOXnlnS0)

[Set up to connect odoo with owl template](https://www.youtube.com/watch?v=CJvaY-VGqwk)

[Use owl useService and orm to interact with model and data](https://www.youtube.com/watch?v=I8E9XszUYGY)
