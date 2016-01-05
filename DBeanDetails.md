#Why API Design is so important ?
+ it immediately divide mission into two pieces : 
	+ code that using such API to get job done;
	+ code that implement such API for it to work;
	+ API design is a perfect example for practicing "divide and conquer strategy";
	+ i personally believe that a good experienced API designer have the ability to manage man into task position and get job done .
		+ because , even if there is only one person(the designer himself) in a project, it is a matter of time, not a matter of capacity .
			+ not include the case that someone also dictates what is done or failed , what is right or wrong on his own territory or line of command , such matter can not solved by just a project. need mind surgeon to assist, by the way , if a man can control what others can think or express, why the hell need a job anyway, he might just a tourist want to get branded then moving to next attractions.
		+ give other condition , such as no API design, constantly change terms, i even don't care to predict what it would be.
		
		
###how DBean help you in API design?
+ the main purpose of DBean is to get rid off POJO from design, because POJO need implementations immediately.
+ with DBean , you can design a set of outer most Service API without a single line of concrete code written.
	+ in such way , you focused on design, and think in both User term and implementation term with organized cleared methodology.
	+ stable service API design utilized "divide and conquer strategy", hence it support the front end(code using such service) and back end(code implementing such service) can work in parallel.
		+ working in parallel with uncoupling manner is a great boost in developing speed.
		+ if you only know scrum and agile and happen don't know API design , you better go to play American football, no judging at all given the salary can only be higher than average programmer.

+ even in implementation stage, you can postpone sub system implementation using interface design, without disturbing your current thought progression.
	+ such method require high design experience(or relentless trying/mind simulation ), cause bad API design cost execution/respond speed without reasonable advantage gain in below way:
		+ code re-usability
		+ modularization
			+ extensibility
		+ runtime flexibility
		+ centralized logic
		+ centralized resource management
		
###what is DBean?
+ DBean in implementation term , it is a Minimal Perfect Hash Table
+ DBean in API Design term is an interface/Class_Type with predefined properties just like the JOPO
	+ and that is why DBean can combine with Java interface to design the outer most Service API


###why so many DBeans is needed?
+ rich determined type system --- we call it service
	+ it is a schema/protocol describing how 2 party exchange information in how many factor
	+ it also help GUI building, it is a clue for each DBean Type at least map to a view/control
+ in general , such API design once done, it can map to WSDL very well, and both programmer and designer don't need to know WSDL details
	+ if you don't decide to using WSDL+SOAP , such meta service information described in Java interface can generate other message instance for 2 party communication.
		+ for example : json
+ design once , export anywhere
+ eliminate any human factor, provide one determined uniform protocol.
	+ special case in 2 party communicate.
	+ private agreement between 2 or more involved programmer in progress of development 
		+ means you can not know/deduce it from definition , Service API interface is poorly designed , implementation do more/less than its premised.
+ please refer to [**from Xserver/Xprotocal to Browser/Server structured system to near future**](SOA_SaaS)