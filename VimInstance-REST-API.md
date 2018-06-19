Entry point: `/api/v1/datacenters`

**1. Adding a VimInstance**

* **CURL**

  curl 'http://localhost:8080/api/v1/datacenters' -i -X POST -H 'project-id: 37074679-7872-4250-80f2-409ca0ac39fd' -H 'Authorization: Bearer f081a008-86dd-4be6-83c3-582b25f8293b' -H 'Content-Type: application/json' -d `string_of_json`

* **Method:**

  `POST`

* **Sample Call:**

  <pre>
    curl 'http://localhost:8080/api/v1/datacenters' -i -X POST -H 'project-id: 37074679-7872-4250-80f2-409ca0ac39fd' -H 'Authorization: Bearer ab555257-2076-4c93-867b-927432c05503' -H 'Content-Type: application/json' -d '{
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

  <pre>
  HTTP/1.1 201 Created
  Content-Type: application/json
  Content-Length: 1676
  {
    "id" : "07241c3b-9d50-44ba-a495-9d3b96c226bd",
    "version" : 0,
    "name" : "An example of a VimInstance",
    "authUrl" : "A Url",
    "tenant" : "demo",
    "username" : "User",
    "password" : "12345",
    "keyPair" : "test-key-pair",
    "location" : {
      "id" : "68374c3b-9d50-44bc-a435-9d3b96c226db",
      "version" : 0,
      "name" : "Berlin",
      "latitude" : "52.525876",
      "longitude" : "13.314400"
    },
    "securityGroups" : [ ],
    "flavours" : [ {
      "id" : "de00be44-6bac-4e69-8e24-77d82d4b63ce",
          "version" : 0,
          "flavour_key" : "m1.tiny",
          "extId" : "1",
          "ram" : 512,
          "disk" : 1,
          "vcpus" : 1
        } ],
        "type" : "openstack",
        "images" : [ {
          "id" : "ab90ae11-267e-4ee6-b623-0d3d42f910ec",
          "version" : 0,
          "extId" : "30ecc9a1-53bb-451a-a9f3-adf460d4cb94",
          "name" : "ImageName",
          "minRam" : 0,
          "minDiskSpace" : 0,
          "minCPU" : "0",
          "diskFormat" : "OPTIONAL.OF(QCOW2)",
          "containerFormat" : "OPTIONAL.OF(BARE)",
          "created" : 1488201198771,
          "updated" : 1488201198771,
          "public" : false
        } ],
        "networks" : [ {
          "id" : "3b772bbb-45fe-4f06-a0e5-c21b9bbe0367",
          "version" : 0,
          "name" : "private1",
          "extId" : "26e791ac-5215-4663-b393-3303e310c42e",
          "external" : false,
          "shared" : false,
          "subnets" : [ {
            "id" : "49920742-992c-4097-aa78-0592498b1d40",
            "version" : 0,
            "name" : "private_subnet",
            "extId" : "fa3a5781-dee1-4b96-8aa9-01488a60acaa",
            "networkId" : "26e791ac-5215-4663-b393-3303e310c42e",
            "cidr" : "192.168.216.0/24",
            "gatewayIp" : "192.168.216.1"
          } ]
        } ],
        "projectId" : "8a387f1e-9a42-43c7-bab0-3915719c6fca",
        "active" : false
      }</pre>

**2. Adding a VimInstance (illustrated by ui)**

* **Step 1:**

  Login by username = `admin` and password = `openbaton`
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/login_screen.png)

* **Step 2:**

  Go to page `Manage PoPs` ->  `PoP instances`
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/go_to_pop.png)
  
  Press button `Register a new PoP`
  
  You can use `Form input` or `File input` in order to enter basic information of the running vim that you want to add. In this case, In below case, I paste json string directly to input form.
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_input_form.png)
  
  Press `Send` button

* **Step 3:**

  If you open javascript debugger, you will be able to inspect the called api with entry point is `/api/v1/datacenters`
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/registor_new_PoP_angular_controller.png)
  
  You may notice that, before send POST request, the request's header is automatically added some attributes such as `Accep` `Authorization`  `Content-type` and `project-id`:
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_custom_header.png)

* **Step 4:**
  
  It will call REST Service with entry point `/api/v1/datacenters` and map into method `create`. In method `create`, continue call to method `add` with parameter are the object vim and project-id
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_first_call2api.png)
  
  UI simutaneously load progress bar
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_progress_bar.png)
    
* **Step 5:**

  Inside `add` method, several smalled tasks executed by order: `validateVimInstance` (validate input json) and `resfresh` (actually to save this vim instance)

  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_add_method.png)
  
  If vim instance have `name`/`tenant`/`keypair`/`username`/`password`/`type` is `null`/empty, or existence is TRUE, this method will throw `BadRequestException` 
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_validatedVimInstance.png)

* **Step 6:**

  After `validatedVimInstance` succeeds, it will get full information by call to a VIM controller. Technically speaking, it will push a request into message queue (RabbitMQ) to ask VIM controller what exactlly it is managing.   

  In order to do that, it will call method `refresh` method
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_refresh_method.png)
  
  Inside `refresh` method, have some small steps:
    
      + Get queue information
      
      + Get full vim information
      
      + Save vim instance into database of NFVO
  
* **Step 7:**

  Get queue information (method `getVim`)
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_getVim_method.png)
    
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_getVim_method2.png)
  
  ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_getVim_method3.png)
  
* **Step 8:**

    Call to VIM controller through RabbitMQ (get full vim information)
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_refresh_executeRPC.png)
    
    Inside `executeRPC`, we create connection, channel, queue to connect to RabbitMQ
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_executeRPC.png)
    
    If we observe in RabbitMQ Management page, a new queue appears, however, we cannot get messages from this queue because it is locked
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_rabbitmq_establish_new_queue.png)
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_get_message_from_mq_management.png)
    
    The receiver is a `test-plugin` which will receive message and return full vim instance information include networks and images that vim instances is managing
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_full_vim_info.png)
       
* **Step 9:**

    After `test-plugin` return information, api will save vim instance information inside it's database, and display on UI the message `created`. It is appeared in the list of all vim instances that NVFO is managing.
    
    ![](https://github.com/nvankhoiws/NFVO/blob/maven-migrate/images/vim_instance_created.png)  
        
**3. Retrieving all VimInstances**

**4. Retrieving a VimInstances**

**5. Updating a VimInstance**

**6. Removing a VimInstances**