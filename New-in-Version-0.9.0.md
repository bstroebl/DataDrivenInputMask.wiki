### Disable widgets
Now you can disable certain input widgets, e.g. a primary key field that is auto-filled by a sequence. The field is still shown but inactive.
To disable a field there are two methods:

1. api-method in DdManager   
`self.ddmanager.enableInputWidget(myLayer, "myFieldName", doEnable)`

2. (easier) configure it in the config table, see [[Usage]]

### Manipulate the mask from your own plugin
DdManager has gotten four new api methods: 
* `getInputWidget()`, 
* `addInputWidget()`, 
* `removeInputWidget()` and 
* `replaceInputWidget()`, 

the latter being the most interesting. It allows running initLayer() and then with getInputWidget() access a widget and its DdAttribute, manipulate the attribute, creat a new widget from it and then replace the original with the newly created (pseudo code):

    ddmanager.initLayer(myLayer)  
    myWidget = ddmananger.getInputWidget(myLayer, "myIntegerField")
    myDdAttribute = myWidget.attribute
    myDdAttribute.enableWidget = False
    myNewWidget = ddui.DdLineEditInt(myDdAttribute)
    ddmanager.replaceInputWidget(myLayer, "myIntegerField", myNewWidget)

This disables the widget, which is - of course - easier to achieve by the methods shown above :-) However this starts getting interesting if - for one reason or another - you want to present only a subset of values to your user in a combo box or a list or tree widget.