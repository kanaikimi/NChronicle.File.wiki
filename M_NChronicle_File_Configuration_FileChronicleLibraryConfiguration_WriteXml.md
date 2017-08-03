# FileChronicleLibraryConfiguration.WriteXml Method 
 

Write configuration to XML via the specified <a href="http://msdn2.microsoft.com/en-us/library/5y8188ze" target="_blank">XmlWriter</a>.

**Namespace:**&nbsp;[NChronicle.File.Configuration](N_NChronicle_File_Configuration)<br />**Assembly:**&nbsp;NChronicle.File (in NChronicle.File.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public void WriteXml(
	XmlWriter writer
)
```

**VB**<br />
``` VB
Public Sub WriteXml ( 
	writer As XmlWriter
)
```

**F#**<br />
``` F#
abstract WriteXml : 
        writer : XmlWriter -> unit 
override WriteXml : 
        writer : XmlWriter -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y8188ze" target="_blank">System.Xml.XmlWriter</a><br /><a href="http://msdn2.microsoft.com/en-us/library/5y8188ze" target="_blank">XmlWriter</a> stream to the configuration file.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/9yt8e1yw" target="_blank">IXmlSerializable.WriteXml(XmlWriter)</a><br />

## See Also


#### Reference
[FileChronicleLibraryConfiguration Class](T_NChronicle_File_Configuration_FileChronicleLibraryConfiguration)<br />[NChronicle.File.Configuration Namespace](N_NChronicle_File_Configuration)<br />NChronicle.SaveConfigurationTo(String)<br />
