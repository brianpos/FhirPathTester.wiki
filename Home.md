Welcome to the FhirPathTester wiki!

Recent Updates:
* The Extract button now includes a tooltip that shows the node that was extracted to produce the value (where is not calculated) - Great for checking expressions that have an | operator in them
* New "Parse" button that validates the fhirpath expression validation not only compiles (is valid fhirpath) but also checks that the  
properties used are valid on the type of the instance in the test pane (even if the example doesn't have the properties included)

Experimental coming in next update:
* tracking the location (as expression) of the cursor in the source pane
* using the tracked location as the context for the extract/validate
* double clicking on an output item to select the element from the source document (and show it's location too)