+ #How to save effort by half when composing/editing XML data file?
	+ the answer is don't use standard XML syntax, use its **Concept** only .
	+ the concept about : SAX parser, Event handling, Visitor Design Pattern .
	+ here is one full workable example:
		+ line start with *'/'* consider as **element_line/event** ;
			+ element can have **Attributes(key/value pair)**
			+ **element_Name** 
				+ which can be considered as a kind of special **Attribute**
		+ line start with '//' consider as **comment_line/event** 
		
		
```
//comments here
	everything below the **comment_line/event** also consider as **comment_line/event**
	/noMatterWhat even if it is an **element_line/event** , still consider as **comment_line/event**
			however , this line/event is 2 level(2 text-indent) below its parent, consider as **error_nesting**
		normal nesting would be 1 level below its parent
```
			
+ 
	+ //comments is special kind of **TXT_data_line**
	+ other type of line consider as TXT data line,example:
		
			
```
whatever text here
	/color black
		//commenting about what is the usage of /color element 
text line 2
	/color red   <---- text data line can have  'element_data_line/event' as child element.
```
		
		
+ 
	+ implement the interface `j40p.tabform.iface.TabFormHdl` to visit a document
	+ see data document as a Set of Event with different types : Element, Text, Comments(can be asked for ignoring/filtered out)
		+ events would be dispatched by `j40p.tabform.impl.TFProcessor` and `base.src.main.java.j40p.tabform.impl.FileParser`
			
			
+ #hence,with below reasoning , you saved half of the usual effort for XML composing task.
	+ with out typing the open tag : \<tag1\> and the closing tag : \</tag1\>
	+ with out xml escape charactor , such as : &nbsp
	+ less easy to nest elements wrong
		+ when doc is too big and complex, error extra indentation can happen, but the parser should stop work and tell you which line is indented wrong;
	+ original XML text block despite '\n' mark
	+ with the ability that **txt_line** can also have **element_line** as child, increasing the descriptive power, and have less "format mark syntax" to memorize.
	
	
+ #its not just for me to be easy , everyone can do it this way:
	+ because i am not rich enough to hire people do such  Redundant/ repeative task for me, 
	+ because there is no hope that some company hire as manager and assign me human resource to use and 'blame taker' to blame when thing goes bad.
	
	
#XML concept is good , and it is referred as "rediscovering of Lisp expression/functionality", since i don't know a thing about Lisp any more, i means: XML concept is double good, worth for rediscovering;

 
+ however , XML standard txt format want to chasing two rabbit at same time
	1. human readable
		+ you don't ever see some human composed xml doc have all data squeezed in to on line
			+ it is still legitimate xml file, and possibly more fast a little bit for machine to process 
			+ but it is very anti-human. both for composing&reading
	2. easy for machine to parse
		+ to many special charactor , not very easy to implement a parser
		+ if it is human readable, it must have a lot redundant charactors mean nothing to the message its about to describe , and not optimized for machine parsing
		

#StructuredTxtFile treat one document as a list of Event with different and Structure info attachment :
+ hasChild;
+ hasSibling;
+ hasBoth;
+ hasNone;


```
/ele1 <--hasBoth
	txt1 <--hasSibling
	//comments1 <--hasSibling
	txt2 <--hasSibling
	/ele2 <--hasNone
/ele3 <--hasSibling
/ele4 <--hasChild
	/ele5 <--hasNone
```
		

+ hence StructuredTxtFile have at least 2 way to record the doc content . 
	+ plain txt(with Indentation) .
	+ a list of event, binary format, easy for machine to parse, not human readable .
	+ not try to cash 2 rabbit at the same time .
		+ smart people just don't like this , it is underestimate his/her capacity or social status .
	+ i just one of the "desperate working for food people" that want legitimate short cuts badly , such short cut called "use my limited brain" i guess.
	
	
+ a lot company count "invention" to make job easier as disobey & uncooperative &  against professional ethics
	+ however using company's resource (or even public resource if it is a listed company) to fight the personal ego fight is totally ethical if you can gather the muscle whom interview by you, and fight it smart and subtle .
	+ aren't such smartness used for the most justified way? after all, no one is hero on the street, protecting oneself's best interest by all mean consider as make the world better place isn't it ? cause "nobody is hero and everybody opinion counts",  as part of the world , yourself better equals world better a little bit. --- totally make sense.
	
#format full example:
```
/Person isAlive=true isActive=flase gender=male
	// basic infomation for a person instance.
	/PeopleLinkage
		/PersonID x10911
		/PersonID x10977
		/PersonID x1677u
	/description
		this person is a fake person which serve the sole purpose of demonstrating the file format.
			/color red   <---- txt data line can have  'element data line' as child element. 
```




+ try to invoke method of FileParser
 	+ `public void parse(File f, TabFormHdl outerhdl);`

 


                


