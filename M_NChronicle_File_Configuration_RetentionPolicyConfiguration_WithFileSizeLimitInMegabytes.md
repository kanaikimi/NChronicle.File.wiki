# RetentionPolicyConfiguration.WithFileSizeLimitInMegabytes Method 
 

Set the file size limit for the output file before it will be archived. The file size limit must be above 50KB. The default file size limit is 100MB;.

**Namespace:**&nbsp;[NChronicle.File.Configuration](N_NChronicle_File_Configuration)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void WithFileSizeLimitInMegabytes(
	long bytes
)
```

**VB**<br />
``` VB
Public Sub WithFileSizeLimitInMegabytes ( 
	bytes As Long
)
```

**F#**<br />
``` F#
member WithFileSizeLimitInMegabytes : 
        bytes : int64 -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>bytes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The maximum file size for the output file in Megabytes.</dd></dl>

## See Also


#### Reference
[RetentionPolicyConfiguration Class](T_NChronicle_File_Configuration_RetentionPolicyConfiguration)<br />[NChronicle.File.Configuration Namespace](N_NChronicle_File_Configuration)<br />
