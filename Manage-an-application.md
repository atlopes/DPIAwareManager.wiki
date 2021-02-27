## Manage screen and forms in an existing application

Once the DPIAwareManager class is within scope, a manager can be instantiated through a regular `CREATEOBJECT()` function call.

How the manager is used by the application depends on the specifics of the framework used by the application.

### Integration with a form manager

If the application has some kind of form manager that instantiates forms prior to show them, the management of each form will start after it's created and before it becomes visible.

```foxpro
DO FORM someform.scx NOSHOW NAME formReference LINKED
* other management stuff
m.DPIManager.Manage(m.FormReference)
m.FormReference.Show()
```

