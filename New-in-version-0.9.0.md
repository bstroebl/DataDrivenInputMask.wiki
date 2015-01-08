### Disable widgets
Now you can disable certain input widgets, e.g. a primary key field that is aout-filled by a sequence. The field is still shown but inactive.
To disable a field there are two methods:

1. api-method in DdManager, example `self.ddmanager.enableInputWidget(myLayer, "myFieldName", doEnable)`

2. (easier) configure it in the config table, see See [[Usage]]
