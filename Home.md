# VIA - A Video Intelligence Analysis Tool
Welcome to the via-web-api wiki!


This wiki is maintained by all submodule owners

***
## Submodules

* Object Detection Module
* Object Tracking Module
* Anomaly Detection Module
* Search Module

This repo is basically a management tool for our integration of submodules.

Integration is done over a web-api where both REST and Socket features are used.

Our aim is to create a tool that is both user friendly and highly functional in terms of providing resources for future work.

The integration heavily relies on nurturing technologies such as Node.JS, React on the frontend and backend of this web api.

***
## Endpoints
| Endpoint URLs      	| Request Types 	| Schema       	|
|--------------------	|---------------	|--------------	|
| /object_detection  	| GET           	| REST         	|
| /anomaly_detection 	| GET, POST     	| REST, Socket 	|
| /search            	| GET           	| Socket       	|
| /object_tracking   	| GET           	| Socket       	|
