# RetentionPolicy.InvokePolicy Method 
 

Archive the output file at the given *path*, naming with time the output file was created.

**Namespace:**&nbsp;[NChronicle.File](N_NChronicle_File)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void InvokePolicy(
	string path
)
```

**VB**<br />
``` VB
Public Sub InvokePolicy ( 
	path As String
)
```

**F#**<br />
``` F#
abstract InvokePolicy : 
        path : string -> unit 
override InvokePolicy : 
        path : string -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the output file.</dd></dl>

#### Implements
[IRetentionPolicy.InvokePolicy(String)](M_NChronicle_File_Interfaces_IRetentionPolicy_InvokePolicy)<br />

## See Also


#### Reference
[RetentionPolicy Class](T_NChronicle_File_RetentionPolicy)<br />[NChronicle.File Namespace](N_NChronicle_File)<br />
