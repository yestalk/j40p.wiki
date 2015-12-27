[how to use 'base.src.main.java.j40p.tabform.impl.FileParser'](howto_Strutured_txt FileParser.md)
#how to use 'base.src.main.java.j40p.tabform.impl.FileParser'
 *impliment the interface 'j40p.tabform.iface.TabFormHdl.java'
      during the parsing process, one pice of data would be mentioned 3 times 
          the data creation stage.
          the data conclusion stage alone with it's childen data element.
          the concluded stage within a children list of a parent data element.

 *try to invoke method of FileParser
   *public void parse(File f, TabFormHdl outerhdl);


#format of the file
      plain txt, similar with XML
      line start with '/' consider as element line , element can have 'Attribute'(key value pair) and 'element Name' which can be considered as kind of special Attribute. example:
             /elementName attr1=v1 attr2=v2 attr3=v3 attr4=v4
      line start with '//' consider as comment line, example:
             //comments here
             //comments is special kind of TXT data line
      other type of line consider as TXT data line,example:
             whatever txt here

#format full example:
     /Person isAlive=true isActive=flase gender=male
        // basic infomation for a person instance.
        /PeopleLinkage
            /PersonID x10911
            /PersonID x10977
            /PersonID x1677u
        /description
            this person is a fake person which serve the sole purpose of demostrating the file format.
                /color red   <---- txt data line can have  'element data line' as child element.

