## Manage screen and forms in an existing application

A main goal of the DPIAwareManager class is to be able to process forms and their controls as developers designed them. For most cases, a regular VFP form does not need to change to become a DPI-aware managed form.

### Setup

To turn a VFP application into a real DPI-aware application, it's necessary to link a modified manifest into the executable file and to integrate the DPIAwareManager class into the project.

The manifest is an XML file with the same name as the executable, with an added extension of `.manifest`. It must be placed in the same folder as the project (`*.pjx`) file.

An example of a DPI-aware manifest of a VFP application:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v1"
		xmlns:v3="urn:schemas-microsoft-com:asm.v3"
		xmlns:ws2005="http://schemas.microsoft.com/SMI/2005/WindowsSettings"
		xmlns:ws2016="http://schemas.microsoft.com/SMI/2016/WindowsSettings"
		manifestVersion="1.0">
	<assemblyIdentity 
		version="1.0.0.0" 
		type="win32" 
		name="DPI testing" 
		processorArchitecture="x86"
	/>
	<description>DPI testing</description>
	<v3:application>
		<v3:windowsSettings>
			<ws2005:dpiAware>true/PM</ws2005:dpiAware>
			<ws2016:dpiAwareness>PerMonitorV2, PerMonitor</ws2016:dpiAwareness>
		</v3:windowsSettings>
	</v3:application>
	<dependency>
	    <dependentAssembly>
	        <assemblyIdentity
	            type="win32"
	            name="Microsoft.Windows.Common-Controls"
	            version="6.0.0.0"
	            language="*"
	            processorArchitecture="x86"
	            publicKeyToken="6595b64144ccf1df"
	        />
	    </dependentAssembly>
	</dependency>
</assembly>
```

To put the DPIAwareManager class within scope, early in the application execute:

```foxpro
DO "DPIAwareManager.prg"
```

Once the DPIAwareManager class is within scope, a manager can be instantiated through a regular `CREATEOBJECT()` function call. That is, at some point of the application:

```foxpro
m.DPIManager = CREATEOBJECT("DPIAwareManager")
```

`m.DPIManager` can be a `PUBLIC` variable or a `LOCAL` of the main program, or it can be added to an application object, whatever best suits an actual scenario.

How the application uses the manager depends on the specifics of the application's framework.

### Integration with a form manager

If the application has some kind of form manager that instantiates forms before showing them, the management of each form will start after it's created and before it becomes visible for the first time.

```foxpro
DO FORM someform.scx NOSHOW NAME formReference LINKED
* other management stuff
m.DPIManager.Manage(m.FormReference)
m.FormReference.Show()
```

### Use without a form manager

If the application creates and shows its forms directly, the manager must be activated by the forms themselves through the standard' DO FORM' command.

In the `Init()` method of a form:

```foxpro
m.DPIManager.Manage(This)
```

(in this case, the variable must be declared as `PUBLIC`, or attached to the `_Screen` object or application object, for the form to be able to reference it).

### ...and the result:

This first image shows the difference between a DPI-aware managed form, on the left, and a DPI-unware form that is managed by Windows, on the right, when being displayed in a High DPI monitor scaled to 150% (notice the difference in sharpness of text and graphics - best viewed in original size).

![Aware vs. Unaware form](https://i.ibb.co/kGys4cZ/aware-vs-unaware.png)

The second image shows the difference between the same DPI-aware managed form, and a non-managed DPI-aware form. Both display sharp text and graphics, but the unmanaged form does not scale to the monitor's text size setting.

![Unmanaged vs. Managed form](https://i.ibb.co/2j7Jw25/managed-vs-unmanaged.png)

