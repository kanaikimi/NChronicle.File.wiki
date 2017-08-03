# RetentionPolicyConfiguration.WithRetentionLimit Method 
 

Set a retention *limit*, defining how many of the newest archived logs are kept, the elder archived logs are deleted. the default retention limit is 20.

**Namespace:**&nbsp;[NChronicle.File.Configuration](N_NChronicle_File_Configuration)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void WithRetentionLimit(
	long limit
)
```

**VB**<br />
``` VB
Public Sub WithRetentionLimit ( 
	limit As Long
)
```

**F#**<br />
``` F#
member WithRetentionLimit : 
        limit : int64 -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>limit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The maximum number of archived log files to keep.</dd></dl>

## See Also


#### Reference
[RetentionPolicyConfiguration Class](T_NChronicle_File_Configuration_RetentionPolicyConfiguration)<br />[NChronicle.File.Configuration Namespace](N_NChronicle_File_Configuration)<br />
