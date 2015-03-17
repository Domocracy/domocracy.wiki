![](http://imageshack.com/a/img540/7558/21X2ua.png)

XML code standard:

* There should be two layouts (short and extended) that will hold both normal and extended views.
* Id of TextView that holds the name must be devName
* Id of ImageView that hold the icon must be devIcon
* Icon should be an ImageView always.
* Extendview icon is introduced by code


Device panel standard:

* Device Panel has an overloaded constructor with an aditional boolean, it's used to define if panel es extendable or not. 
* Device Panel override longClick method that call modify device methods (Open a new menu, etc...)
* Device Panel has a method to change the icon "setIcon(...)". Do not override it and do not use another kind of icon or view as icon.