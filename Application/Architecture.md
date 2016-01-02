# ApplicationArchitecture
The application is designed as SOA. As you see in the following diagram, we have an frontend application (diveded in server side and client side part) which is communicating with several data services.
For each topic presented on the website I have designed one service layer: Jobs, Skills, References and Links.

[[https://github.com/rebel-l/WebCvApp/wiki/UML/images/ApplicationArchitecture.png|alt=application architecture]]

All the data services are exchanging data as JSON. The communication ist REST using http. How these service work in behind is not interesting so far. If you want to details about it, have a look into the specific repositories having _WebCv_ as prefix.
The manager has the same design as the website, communicating with the same services. Only difference here is, that they are allowed to access the services with write permission.

## Orchestration Layer
The orchestration layer is just a kind of proxy for all services. It knows what request needs to connect to which service. The main reason is to avoid many [CORS](http://enable-cors.org/) configuration. You have just to enable CORS for the orchestration layer. Security can be also increased by controling which service are allowed to be connected by the outside world. For my project this reason is not so important at the moment.
