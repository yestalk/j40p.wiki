#Why API Design is so important ?
+ it immediately divide mission into two pieces : 
	+ code that using such API to get job done;
	+ code that implement such API for it to work;
	+ API design is a perfect example for practicing "divide and conquer strategy";
	+ i personally believe that a good experienced API designer have the ability to manager man into task position and get job done .
		+ because , even if there only one(the designer himself) in a project, it is a matter of time, not a matter of capacity .
		+ give other condition , such as no API design, constantly change terms, i even don't care to predict what it would be.
		
		
###how DBean help you in API design?
+ the main purpose of DBean is to get rid off POJO from design, because POJO need implementations immediately.
+ with DBean , you can design a set of outer most Service API with out a single concrete code written.
	+ in such way , you focused on design, and think  in both User term and implementation term with organized cleared methodology.
	+ stable service API design support utilized "divide and conquer strategy", hence the front end(code using such service) and back end(code implementing such service) can work in parallel.
		+ working in parallel with uncoupling manner is a great boost in developing speed.

+ even in implementation stage, you can postpone sub system implementation using interface design, without disturbing your current thought progression.
	+ such method require high experience, cause bad API design cost execution/respond speed without reasonable advantage gain in below way:
		+ code re-usability
		+ modularization
			+ extensibility
		+ runtime flexibility
		+ centralized logic
		+ centralized resource management
		
###what is DBean?
+ DBean in implementation term , it is a Minimal Perfect Hash Table
+ DBean in API Design term is a interface/Type with predefined property just like the JOPO
	+ and that is why DBean can combine with Java interface to design the outer most Service API


###why so many DBeans is needed?
+ rich determined type system --- we call it service
	+ it is a schema/protocol describe how 2 party exchange information in how many factor
	+ it also help GUI building, it is a clue for each DBean Type at least map to a view/control
+ in general , such API design once done, it can map to WSDL very well, and both programmer and designer don't need to know WSDL details
	+ if you don't decide to using WSDL+SOAP , such meta service information described in Java interface can generate other message instance for both side communication
		+ for example : json
+ design once , export anywhere
+ eliminate any human factor, provide one determined uniform protocol.
	+ special case in 2 party communicate.
	+ private agreement between 2 or more involved programmer in progress of development 
		+ means you can not know/deduce it from definition , Service API interface is poorly designed , implementation do more/less than it premised.
+ please refer to [**from Xserver/Xprotocal to Browser/Server structured system to near future**](SOA_SaaS)

		