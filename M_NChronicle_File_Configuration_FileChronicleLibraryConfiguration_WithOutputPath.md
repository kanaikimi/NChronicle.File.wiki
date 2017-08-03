# FileChronicleLibraryConfiguration.WithOutputPath Method 
 

Set the file *path* in which rendered records are appended, the path maybe absolute or relative to the application's working directory. The default file path is the application's working directory with the file name 'chronicle.log'.

**Namespace:**&nbsp;[NChronicle.File.Configuration](N_NChronicle_File_Configuration)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void WithOutputPath(
	string path
)
```

**VB**<br />
``` VB
Public Sub WithOutputPath ( 
	path As String
)
```

**F#**<br />
``` F#
member WithOutputPath : 
        path : string -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file path to append records to.</dd></dl>

## See Also


#### Reference
[FileChronicleLibraryConfiguration Class](T_NChronicle_File_Configuration_FileChronicleLibraryConfiguration)<br />[NChronicle.File.Configuration Namespace](N_NChronicle_File_Configuration)<br />
