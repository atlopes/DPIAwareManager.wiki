## Specialized DPI-aware management

The DPI-aware manager may grant the application forms or any of their objects full or partial control of the management process.

Besides not process an object when it is required due to changes in the display environment when the object sets its property `DPIAware = .F.`, the manager may give the object the opportunity of reacting to the changes in a specialized manner.

### The DPIAwareSelfControl property

As the manager process the object tree, at every control it queries for the presence of the `DPIAwareSelfControl` property. If it is not present, the manager will continue in full control of the process.

When `DPIAwareSelfControl = 1`, the manager calls a method of the object named `DPIAwareSelfManager()`, passing the values of the current and future values of the DPI scale. For instance, the equivalent of `m.obj.DPIAwareSelfManager(100, 150)`. The method must have been defined at some point in the subclassing hierarchy of the control.

When `DPIAwareSelfControl = 2`, the manager calls a method of the form containing the object named `DPIAwareControlsManager()`, passing the values of the current and future values of the DPI scale, and a reference to the object. For instance, the equivalent of `m.frm.DPIAwareControlsManager(100, 150, m.obj)`. The method must be defined in the form, and as it happens with VFP forms this does not require an explicit subclassing.

When `DPIAwareSelfControl = 3`, the manager calls a method of a specialized _Screen object named `DPIAwareScrenManager.DPIAwareControlsManager()`, passing the values of the current and future values of the DPI scale, and a reference to the object. For instance, the equivalent of `_Screen.DPIAwareScrenManager.DPIAwareControlsManager(100, 150, m.obj)`. The `DPIAwareScrenManager` object is an instantiation of the `DPIAwareScreenManager` class, which is defined in the same program file of the DPI-aware manager.

In any case, when the methods return `.T.` the manager continues to process the object and its contained objects if it is a container.

If the methods return `.F.`, the manager will stop the management process for the object and its sub-controls.

