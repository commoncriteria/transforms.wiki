Welcome to the transforms wiki! This wiki page will document the xml tags that can be used and provide some examples

**General structure of an SFR**

    <f-component id="ABC_ABC_EXT.1" name="Component Name">
     <f-element id="ABC_ABC_EXT.1.1">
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

The type is set using; status="threshold" or status="sel-based" or status="objective" or status="optional"
*  Example:  ```<f-element id="ABC_ABC_EXT.1.1" status="objective">```

**Assurance Activity**

The assurance activity represents the work a NIAP Lab will perform to validate that a requirement has been met. Tests should be precise and repeatable. The general structure of an AA is as follows;

     <aactivity>
      <tss>
      </tss>
      <guidance>
      </guidance>
      <tests>
        <testlist>
           <test>
           </test>
           <test>
           </test>
        </testlist>
      </tests>
     </aactivity>