*PLEASE NOTICE*
  
  This document is wrote under preference of API document publish by openbaton. You can see full document here: [API DOC](http://get.openbaton.org/api/ApiDoc.pdf)

**I. PREREQUISITE**
----
  - Some API need token or/and project id. This describes how to get token and where to grab project id when you are running project.

    _Note: token and project id have uuid format._
    
  - Most of APIs presented by curl, if you prefer use a software client like Postman, you can generate normal calling followed by this guide:
      + Go into Postman, then press to button "Import", select "raw" tab. then press OK, Postman will automatically convert to a easy-look, normal request.
  
  
***1. Get token***
* **CURL**

  curl -v -u openbatonOSClient:secret -X POST http://localhost:8080/oauth/token -H "Accept:application/json" -d "username=admin&password=openbaton&grant_type=password"

* **Method:**

  `POST`

* **Sample Call:**

  curl -v -u openbatonOSClient:secret -X POST http://localhost:8080/oauth/token -H "Accept:application/json" -d "username=admin&password=openbaton&grant_type=password"

* **Sample Response:**

  <pre>{
    "value": "08365a4b-9607-4397-80ad-4183cc5fc9b6",
    "expiration": "Jun 12, 2018 9:58:09 PM",
    "tokenType": "bearer",
    "refreshToken": {
      "expiration": "Jul 12, 2018 9:38:09 PM",
      "value": "7bcc14f0-1afd-4c18-919b-fb2aa36ee7ca"
    },
    "scope": [
      "read",
      "write"
    ],
    "additionalInformation": {}
  }</pre>

* **Notes:**

  The value of attribute "value" is token string. In this example, token is `08365a4b-9607-4397-80ad-4183cc5fc9b6`

***2. Get project id***

  In order get project-id, you need start openbaton, enter into browser the following url after that, navigate to page of project list.

* **URL**

  http://localhost:8080/#/projects

* **Notes:**
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/project-id.png)

## II. Network Service Descriptor REST API

## III. Virtual Network Function Descriptor REST API

## IV. Network Service Record REST API

## V. Virtual Network Function Records REST API

## VI. VimInstance REST API
  
   Read [VIM Instance REST API](https://github.com/nvankhoiws/NFVO/wiki/VimInstance-REST-API) page
   
## VII. VNFPackage REST API

## VIII. User REST API

## IX. Project REST API

## X. Key REST API

## XI.  Virtual Network Function Manager (VNFM) REST API

## XII.  Other REST API
