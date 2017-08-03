# FileChronicleLibraryConfigurationDelegate Delegate
 

A function to configure a [FileChronicleLibrary](T_NChronicle_File_FileChronicleLibrary).

**Namespace:**&nbsp;[NChronicle.File.Delegates](N_NChronicle_File_Delegates)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public delegate void FileChronicleLibraryConfigurationDelegate(
	FileChronicleLibraryConfiguration configuration
)
```

**VB**<br />
``` VB
Public Delegate Sub FileChronicleLibraryConfigurationDelegate ( 
	configuration As FileChronicleLibraryConfiguration
)
```

**F#**<br />
``` F#
type FileChronicleLibraryConfigurationDelegate = 
    delegate of 
        configuration : FileChronicleLibraryConfiguration -> unit
```

<br />

#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: [NChronicle.File.Configuration.FileChronicleLibraryConfiguration](T_NChronicle_File_Configuration_FileChronicleLibraryConfiguration)<br />The [FileChronicleLibrary](T_NChronicle_File_FileChronicleLibrary) configuration.</dd></dl>

## See Also


#### Reference
[NChronicle.File.Delegates Namespace](N_NChronicle_File_Delegates)<br />
