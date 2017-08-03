# IRetentionPolicy.InvokePolicy Method 
 

Invoke the file retention policy on the output file at the given *path*.

**Namespace:**&nbsp;[NChronicle.File.Interfaces](N_NChronicle_File_Interfaces)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
void InvokePolicy(
	string path
)
```

**VB**<br />
``` VB
Sub InvokePolicy ( 
	path As String
)
```

**F#**<br />
``` F#
abstract InvokePolicy : 
        path : string -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the output file.</dd></dl>

## See Also


#### Reference
[IRetentionPolicy Interface](T_NChronicle_File_Interfaces_IRetentionPolicy)<br />[NChronicle.File.Interfaces Namespace](N_NChronicle_File_Interfaces)<br />
