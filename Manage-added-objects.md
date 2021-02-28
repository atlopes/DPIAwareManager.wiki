## Manage objects added at runtime

Visual controls can be added to a form at runtime and immediately placed and dimensioned taking into account the current DPI scale.

The manager must be notified that the control is added. Normally, this will be done when the control becomes visible, as it happens with forms. The dimensional and positional properties of the control must be set as if they would be inserted into a 100% monitor.

The DPIAwareManager program file includes an example for a OptionGroup subclass that may be used as a template.

```foxpro
* a template for DPI-aware classes
DEFINE CLASS DPIAware_Optiongroup AS OptionGroup

	DPIAware = .NULL.

	FUNCTION Visible_Assign (Visibility AS Logical)

		This.Visible = m.Visibility
		IF m.Visibility AND ISNULL(This.DPIAware)
			IF TYPE("Thisform") == "O" AND PEMSTATUS(Thisform, "DPIAware", 5) AND Thisform.DPIAware
				This.DPIAware = .T.
				Thisform.DPIAwareManager.AddControl(This)
			ELSE
				This.DPIAware = .F.
			ENDIF
		ENDIF

	ENDFUNC

ENDDEFINE
```

When the control becomes visible for the first time, it uses the reference to the DPI-aware manager that all managed forms register, and calls the `AddControl()` method to become noticed.

An example of adding managed controls at runtime is presented in the testing form:

```foxpro
Thisform.AddObject("opgAdded", "DPIAware_OptionGroup")
WITH Thisform.opgAdded AS DPIAware_OptionGroup
	.ButtonCount = 2
	.Top = 176
	.Left = 100
	.AutoSize = .T.
	.SetAll("AutoSize", .T.)
	.Visible = .T.
ENDWITH
```

That is, set the properties as if the target display is scaled to 100%, and make it visible: the DPI-aware manager will adjust the position and dimension of the added control.