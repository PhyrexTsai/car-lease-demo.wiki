# Introduce Car Lease

## Build

- Build on IBM Bluemix by click button.  
- This button will create the project automatically, after than the project will show up on the browser.  
[![Deploy to Bluemix with PhyrexTsai version](https://bluemix.net/deploy/button.png)](https://bluemix.net/deploy?repository=https://github.com/PhyrexTsai/car-lease-demo.git)  

## Bluemix Dashboard

- Bluemix will fork this project from github than clone to its project bucket named [https://hub.jazz.net/](https://hub.jazz.net/)  
- Bluemix dashboard will show all the project your created, and you can click in to see more detail.  
- Project overview  
    - [https://hub.jazz.net/project/blockchaincode/car-lease-demo-blockchaincode-2039/overview](https://hub.jazz.net/project/blockchaincode/car-lease-demo-blockchaincode-2039/overview)
- Edit code
    - Bluemix provide online editor, it use github to control the code version.
    - [https://hub.jazz.net/project/blockchaincode/car-lease-demo-blockchaincode-2039/code](https://hub.jazz.net/project/blockchaincode/car-lease-demo-blockchaincode-2039/code)
- Build & Deploy
    - Use pipeline to handle the project deploy process.  
    - [https://hub.jazz.net/pipeline/blockchaincode/car-lease-demo-blockchaincode-2039](https://hub.jazz.net/pipeline/blockchaincode/car-lease-demo-blockchaincode-2039)

## About Car Lease project

### Method
- Create
    - Create vehicle 
- Regulator → Manufacturer
    - Set vehicle template	
- Manufacturer → Dealership
    - Transfer vehicle to dealership
- Dealership → Lease Company	
    - Transfer vehicle to Lease Company
- Lease Company → Leasee
    - Lease vehicle to user
- Leasee → Scrap Merchant
    - Scrap vehicle

### Client Side
- [car-lease-demo/Client_Side](https://github.com/PhyrexTsai/car-lease-demo/tree/master/Client_Side)
- client side to handle the web view and using javascript to render html.

#### html
- Render page view, and declare javascript which used in this page.

#### JavaScript
- Using jQuery
- Handle the dynamic data, and animation rendering.

### Server Side
- [car-lease-demo/Server_Side](https://github.com/PhyrexTsai/car-lease-demo/tree/master/Server_Side)
- receive client side request than response calculate result from chaincode, blockchain, etc.

### app.js
- Includes all REST APIs.
- Define all method on car lease, also can use REST APIs do CRUD.
- Trace code via `/Server_Side` with `CRUD`

## Reference

[https://github.com/IBM-Blockchain/car-lease-demo](https://github.com/IBM-Blockchain/car-lease-demo)