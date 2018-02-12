# The FISH ISA100.11a Simulation 
ISA100.11a is a wireless networking standard specifically designed for high reliability industrial control applications.  The standard utilizes an 802.15.4 physical layer and then redefines everything from the data link (DL) layer upwards.  The purpose of this page is to help you learn the FISH implementation of the ns3 ISA100.11a simulator.


# The ISA 100 Simulator Documentation 
Located in the ''doc'' directory of the ISA100 SVN repository is a document written specifically to describe the FISH simulation.  It's a relatively brief, very high level document but it should give you a rough idea of what classes do what and how the different objects in the simulator interact.  After reading this document, you can start going through the code with the help of the ISA 100 doxygen page for the code that you generate yourself as described [[int:ns:install|here.]]

# The Standards
Before diving into the standards documents, it's useful to read over a few survey papers that provide an overview of the ISA 100 standard and wireless networking for automation in general.  Some good ones are {{:int:ns:06102417.pdf|here}} and {{:int:ns:futureinternet-02-00096.pdf|here}}.

The 802.15.4 and ISA100 standards documents are located in the ''doc'' directory of the FISH ISA100 simulation code SVN repository.  These documents are difficult to read start to finish and you should not attempt this.  However, you should at least scan the table of contents and the intro sections to each chapter to get an idea of what the documents contain.  As you develop your simulation, you will almost certainly be referring to these documents to see if what you're doing does/doesn't satisfy the standards.

