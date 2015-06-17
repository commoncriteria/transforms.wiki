Welcome to the transforms wiki! This wiki page will document the xml tags that can be used and provide some examples

**General structure of an SFR**

    <f-component id="XXX_XXX_EXT.1" name="Component Name">
     <f-element id="XXX_XXX_EXT.1.1">
       <title>
       </title>
       <note role="application">
       </note>
       <aactivity>
       </aactivity>
     </f-element>
</f-component>

**Types of SFR's**

There are generally four types of requirements; mandatory, selection based, objective, optional

The type is set using; status="sel-based" or status="objective" or status="optional"
*  Example:  ```<f-element id="XXX_XXX_EXT.1.1" status="objective">```