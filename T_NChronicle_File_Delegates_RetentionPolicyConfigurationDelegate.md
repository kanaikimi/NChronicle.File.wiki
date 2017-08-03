# RetentionPolicyConfigurationDelegate Delegate
 

A function to configure a [RetentionPolicy](T_NChronicle_File_RetentionPolicy).

**Namespace:**&nbsp;[NChronicle.File.Delegates](N_NChronicle_File_Delegates)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public delegate void RetentionPolicyConfigurationDelegate(
	RetentionPolicyConfiguration configuration
)
```

**VB**<br />
``` VB
Public Delegate Sub RetentionPolicyConfigurationDelegate ( 
	configuration As RetentionPolicyConfiguration
)
```

**F#**<br />
``` F#
type RetentionPolicyConfigurationDelegate = 
    delegate of 
        configuration : RetentionPolicyConfiguration -> unit
```

<br />

#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: [NChronicle.File.Configuration.RetentionPolicyConfiguration](T_NChronicle_File_Configuration_RetentionPolicyConfiguration)<br />The [RetentionPolicy](T_NChronicle_File_RetentionPolicy) configuration.</dd></dl>

## See Also


#### Reference
[NChronicle.File.Delegates Namespace](N_NChronicle_File_Delegates)<br />
