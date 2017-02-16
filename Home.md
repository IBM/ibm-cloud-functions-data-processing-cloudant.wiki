# Getting Started with OpenWhisk and Cloudant Data Processing
This wiki contains the getting started content posted to both [Bluemix](https://console.ng.bluemix.net/openwhisk/) and the [Accelerate developer advocacy](https://developer.ibm.com/accelerate/) site.

## Bluemix tile title and description
**Respond to database changes**
_Create auto-scaling actions that execute logic when text or images are inserted into a Cloudant database._

## Accelerate intro
A new programming model has emerged for cloud-native applications that lets developers write code that responds to events, such as records inserted or updated in a database. Platforms like OpenWhisk provide the runtime environment to manage the containers to run that code, and automate the complete create, start, stop, destroy lifecycle of the compute resources needed. Because code runs only in response to events and is billed for the milliseconds used, rather than for idle resources reserved, this results in a better match between the cost of cloud resources consumed and business value earned.

## Accelerate overview
This project shows the power of serverless, event-driven architectures to execute code in response to database changes. It demonstrates two OpenWhisk actions, written in JavaScript that write and read text and image data to Cloudant, a hosted Apache CouchDB service. The use case demonstrates how actions can work with data services and execute logic in response to database changes.

One action connects to Cloudant and inserts text and binary data as an attachment. It is defined with package variables that provide it with Cloudant credentials as environment variables. It is uploaded to the OpenWhisk platform, where it can be invoked manually to test. A second action is created to respond to changes inserted into Cloudant by the first action. Instead of being manually invoked by the developer, a trigger and mapping rule are defined that bind it to the Cloudant database and listen for changes.

## Accelerate flow and diagram
1. The developer uploads and invokes the first action manually, this connects to Cloudant and inserts data.
2. The data insert in turn fires an event called a trigger. This trigger is mapped to a second action by a rule.
3. The second action executes in response to the event, inspects the data, and logs information to the console.

## Accelerate components
* OpenWhisk
* Cloudant

## Accelerate technology
* OpenWhisk
* Cloudant

## Accelerate links
* TBD

## Accelerate blog post
Data Processing with Cloudant – Responding to database changes in an event-driven architecture

Computing has fundamentally changed as the Internet shifts away from human driven, request/response web applications. New cloud-native microservices are more and more likely to respond to machine or system initiated events than they are to human driven HTTP requests. This trends will continue as "things" outnumber humans on the Internet.

New computing models are emerging to address this trend, one of the most interesting is called "serverless." 

