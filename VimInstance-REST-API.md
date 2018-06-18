Entry point: `/api/v1/datacenters`

**1. Adding a VimInstance**

* **CURL**

  <pre>
  curl 'http://localhost:8080/api/v1/datacenters' -i -X POST -H 'project-id: 8a387f1e-
  9a42-43c7-bab0-3915719c6fca' -H 'Authorization: Bearer e92dfd35-4a7e-4d33-9592-
  5f1ac595095e' -H 'Content-Type: application/json' -d `string_of_json` </pre>

* **Method:**

  `POST`

* **Sample Call:**

  <pre>
    curl 'http://localhost:8080/api/v1/datacenters' -i -X POST -H 'project-id: 37074679-7872-4250-80f2-409ca0ac39fd' -H 'Authorization: Bearer 320acb15-7d52-451a-929a-04d47383d8cd' -H 'Content-Type: application/json' -d '{
        "name":"test-vim-instance",
        "authUrl":"http://192.168.0.5:5000/v2.0",
        "tenant":"tenantName",
        "username":"userName",
        "password":"password",
        "keyPair":"keyName",
        "securityGroups": [
          "securityName"
        ],
        "type":"test",
        "location":{
          "name":"Berlin",
          "latitude":"52.525876",
          "longitude":"13.314400"
        }
      }'</pre>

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

**2. Get project id**

  In order get project-id, you need start openbaton, enter into browser the following url after that, navigate to page of project list.

* **URL**

  http://localhost:8080/#/projects

* **Notes:**
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/project-id.png)

**2. Retrieving all VimInstances**

**3. Retrieving a VimInstances**

**4. Updating a VimInstance**

**5. Removing a VimInstances**