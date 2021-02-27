## Manage screen and forms in an existing application

Once the DPIAwareManager class is within scope, a manager can be instantiated through a regular `CREATEOBJECT()` function call. That is, at some point of the application:

```
m.DPIManager = CREATEOBJECT("DPIAwareManager")
```

How the manager is used by the application depends on the specifics of the framework used by the application.

### Integration with a form manager

If the application has some kind of form manager that instantiates forms before showing them, the management of each form will start after it's created and before it becomes visible for the first time.

```
DO FORM someform.scx NOSHOW NAME formReference LINKED
* other management stuff
m.DPIManager.Manage(m.FormReference)
m.FormReference.Show()
```

### Use without a form manager

If the application creates and shows its forms directly, through the standard `DO FORM` command, the manager must be activated by the forms themselves.

In the `Init()` method of a form:

```
m.DPIManager.Manage(This)
```

(in this case, the variable must be declared as `PUBLIC`, or attached to the `_Screen` object, for the form to be able to reference it).

### ...and the result:

This first image shows the difference between a DPI-aware managed form, on the left, and a DPI-unware form that is managed by Windows, on the right, when being displayed in a High DPI monitor scaled to 150% (notice the difference in sharpness of text and graphics - best viewed in original size).

![Aware vs. Unaware form](https://i.ibb.co/kGys4cZ/aware-vs-unaware.png)

The second image shows the difference between the same DPI-aware managed form, and a non-managed DPI-aware form. Both display sharp text and graphics, but the unmanaged form does not scale to the monitor's text size setting.

![Unmanaged vs. Managed form](https://i.ibb.co/2j7Jw25/managed-vs-unmanaged.png)

