# RetentionPolicy.Configure Method 
 

Configure this [RetentionPolicy](T_NChronicle_File_RetentionPolicy) with the specified options.

**Namespace:**&nbsp;[NChronicle.File](N_NChronicle_File)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void Configure(
	RetentionPolicyConfigurationDelegate configurationDelegate
)
```

**VB**<br />
``` VB
Public Sub Configure ( 
	configurationDelegate As RetentionPolicyConfigurationDelegate
)
```

**F#**<br />
``` F#
member Configure : 
        configurationDelegate : RetentionPolicyConfigurationDelegate -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>configurationDelegate</dt><dd>Type: [NChronicle.File.Delegates.RetentionPolicyConfigurationDelegate](T_NChronicle_File_Delegates_RetentionPolicyConfigurationDelegate)<br />A function to set [RetentionPolicy](T_NChronicle_File_RetentionPolicy) configuration.</dd></dl>

## See Also


#### Reference
[RetentionPolicy Class](T_NChronicle_File_RetentionPolicy)<br />[NChronicle.File Namespace](N_NChronicle_File)<br />
