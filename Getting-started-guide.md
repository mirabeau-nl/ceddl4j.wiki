
## 1. Hello world example

Let’s start with a ‘Hello world’ example. 
We create a data layer object, a page sub object and a pageInfo sub object. On the pageInfo sub object we set the pageID to ‘Hello World’.

    DigitalData ddb = DigitalData.create() // Create the Digital Data base object
        .page()                            // Create and go to the page sub object
	.pageInfo()                        // Create and go to the pageInfo sub object
	.pageID("Hello World!")            // Set the pageID to "Hello World"
	.endPageInfo()                     // Leave the pageInfo object, we are back at page
	.endPage();                        // Leave the page object, we are back at Digital Data

To get the data layer contents as a Java String, simply call the toString() method on the DigitalData object.
A couple more examples can be found [here](https://github.com/mirabeau-nl/ceddl4j/tree/master/src/examples/java/nl/mirabeau/ceddl4j/examples/basic).


