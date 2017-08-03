# FileChronicleLibraryConfiguration.Ignoring Method (ChronicleLevel[])
 

Ignore records of the specified *levels*.

**Namespace:**&nbsp;[NChronicle.File.Configuration](N_NChronicle_File_Configuration)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void Ignoring(
	params ChronicleLevel[] levels
)
```

**VB**<br />
``` VB
Public Sub Ignoring ( 
	ParamArray levels As ChronicleLevel()
)
```

**F#**<br />
``` F#
member Ignoring : 
        levels : ChronicleLevel[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>levels</dt><dd>Type: ChronicleLevel[]<br />ChronicleLevels to ignore records of.</dd></dl>

## Remarks
This can be invoked multiple times with further *levels* to ignore, therefore invoking Ignoring(ChronicleLevel[]) once with 3 ChronicleLevels and invoking Ignoring(ChronicleLevel[]) 3 times with each of the same ChronicleLevels is semantically synonymous. As an exception, as the default collection of record levels listened to are volatile, if the levels listened to are still their default, invoking Ignoring(ChronicleLevel[]) will clear these levels and ignore records only of those *levels* specified in that and future invocations. The default listened to levels are: CriticalWarningSuccessInfo

## See Also


#### Reference
[FileChronicleLibraryConfiguration Class](T_NChronicle_File_Configuration_FileChronicleLibraryConfiguration)<br />[Ignoring Overload](Overload_NChronicle_File_Configuration_FileChronicleLibraryConfiguration_Ignoring)<br />[NChronicle.File.Configuration Namespace](N_NChronicle_File_Configuration)<br />[FileChronicleLibraryConfiguration.ListeningTo(ChronicleLevel[])](M_NChronicle_File_Configuration_FileChronicleLibraryConfiguration_ListeningTo)<br />[FileChronicleLibraryConfiguration.ListeningToAllLevels()](M_NChronicle_File_Configuration_FileChronicleLibraryConfiguration_ListeningToAllLevels)<br />[FileChronicleLibraryConfiguration.NotListening()](M_NChronicle_File_Configuration_FileChronicleLibraryConfiguration_NotListening)<br />
