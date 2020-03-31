Welcome to the spring-boot-barter-app wiki!

# 1.Print All Users

Returns all user records in user_info  table.

### •URL: /printAllUsers

### •Method: GET

### •URL Params: None

### •Data Params: None

### •Success Response:
	Code: 200
     Content: SELECT * from user_info:
	id, firstName, lastName, addr, phone, email, createdAt

### •Error Response:
	Code: 404 NOT FOUND
     Content: {"timestamp":"","status":404,"error":"Not Found","message":"No message available","path":"/ printAllUsers"}

### •Sample Call:
$ curl  http://localhost:8080/printAllUsers

SELECT * from user_info:

id, FirstName, LastName, Address, Phone, Email, Created At

1, John, Doe, 123 Main St., 123456, johndoe@gmail.com, 2020-03-30 17:19:24.0

# 2. Print All Items

Returns all item details available in item_info able.
### •URL: /printAllItems

### •Method: GET

### •URL Params: None

### •Data Params: None

### •Success Response:
	Code: 200
     Content: SELECT * from item_info:
              id, ItemName, Unit, Created At

### •Error Response:
	Code: 404 NOT FOUND
      Content: {"timestamp":"","status":404,"error":"Not Found","message":"No message 
                 available","path":"/printAllItems"}

### •Sample Call:
$ curl  http://localhost:8080/printAllItems

SELECT * from item_info:

id, ItemName, Unit, Created At 

1, banana, lb, 2020-03-30 20:45:30.0

2, beans, lb, 2020-03-30 20:51:02.0

3, rice, lb, 2020-03-30 20:57:39.0

4, Face mask, count, 2020-03-30 20:58:02.0

5, Sanitizing Wipes, count, 2020-03-30 20:58:14.0

6, milk, gallon, 2020-03-30 20:58:31.0

7, rope, meter, 2020-03-30 20:58:59.0

8, flour, lb, 2020-03-31 14:33:24.0

# 3. Print Offer and Request Details

Returns all offer/request records in offer_request_details able.

### •URL : /printAllOfferRequest

### •Method: GET

### •URL Params: None

### •Data Params: None

### •Success Response:
	Code: 200
     Content: SELECT * from offer_request_details:
           id, Item Id, Person Id, Quantity, Type, Created At

### •Error Response:
	Code: 404 NOT FOUND
     Content: {"timestamp":"","status":404,"error":"Not Found","message":"No message 
              available","path":"/printAllOfferRequest"}

### •Sample Call:

$ curl  http://localhost:8080/printAllOfferRequest

SELECT * from offer_request_details:

id, Item Id, Person Id, Quantity, Type, Created At 

1, 1, 1, 1, offer, 2020-03-30 20:49:27.0

2, 2, 1, 1, request, 2020-03-30 20:51:41.0

3, 3, 3, 2, request, 2020-03-31 14:43:02.0

4, 4, 3, 1, request, 2020-03-31 14:59:51.0

# 4. Create a User

Add a new user record in user_info able.

### •URL: /addUser

### •Method: POST

### •URL Params: None

### •Data Params: firstName, lastName, address, email, phone

### •Success Response:
             Code: 200
          Content: Content-Type: application/json;charset=UTF-8
           Content-Length: 15

### •Error Response:
	Code: HTTP/1.1 404 
	Content-Type: application/json;charset=UTF-8
	Transfer-Encoding: chunked
	Date: Tue, 31 Mar 2020 21:15:21 GMT
	
	{"timestamp":"2020-03-31T21:15:21.111+0000","status":404,"error":"Not Found","message":"No message available","path":"/addUser"}
	
### •Sample Call:

$ curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Victor\", \"lastName\": \"Hugo\", \"address\": \"456 Allegra St.\",\"email\": \"hugos@gmail.com\",\"phone\": \"890-345-2345\"}" "http://localhost:8080/addUser"

HTTP/1.1 200 

Content-Type: application/json;charset=UTF-8

Content-Length: 15

Date: Tue, 31 Mar 2020 21:12:36 GMT

# 5. Create an Item

Add a new item into item_info able.

### •URL: /addItem

### •Method: POST

### •URL Params: None

### •Data Params:itemName,unit
 
### •Success Response:
              Code: 200
            Content: Content-Type: application/json;charset=UTF-8
             Content-Length: 15

### •Error Response:
	Code: HTTP/1.1 404 
	Content-Type: application/json;charset=UTF-8
	Transfer-Encoding: chunked
	Date: Tue, 31 Mar 2020 21:35:16 GMT	
	{"timestamp":"2020-03-31T21:35:16.041+0000","status":404,"error":"Not Found","message":"No message available","path":"/addItem"}

### •Sample Call:

$ curl -i -H "Accept: application/json" -H "Contication/json" -X POST --data "{\"itemName\": \"flour\", \"unit\": \"lb\"}" "http://localhost:8080/addItem"

HTTP/1.1 200 

Content-Type: application/json;charset=UTF-8

Content-Length: 15

Date: Tue, 31 Mar 2020 21:33:24 GMT

# 6. Create an Offer or Request of an Item

Create a new offer or request record in offer_request_details table.

### •URL: /addOfferRequest

### •Method: POST

### •URL Params: None

### •Data Params:itemID,personID,quantity,type

### •Success Response:
              Code: 200
            Content: Content-Type: application/json;charset=UTF-8
             Content-Length: 15

### •Error Response:
	Code: HTTP/1.1 404 
	Content-Type: application/json;charset=UTF-8
	Transfer-Encoding: chunked
	Date: Tue, 31 Mar 2020 21:35:16 GMT	
	{"timestamp":"2020-03-31T21:35:16.041+0000","status":404,"error":"Not Found","message":"No message available","path":"/addOfferRequest"}

### •Sample Call:

$ curl -i -H "Accept: application/json" -H "Contication/json" -X POST --data "{\"itemID\": \"3\", \"personID\": \"3\", \"quantity\": \"2\",\"type\": \"request\"}" "http://localhost:8080/addOfferRequest"

HTTP/1.1 200 

Content-Type: application/json;charset=UTF-8

Content-Length: 15

Date: Tue, 31 Mar 2020 21:43:02 GMT

# 7. Update Offer or Request Record

Update a request or offer record with a new quantity.

### •URL: /updateOfferRequest

### •Method: POST

### •URL Params: None

### •Data Params:quantity,itemID,personID

### •Success Response:
              Code: 200
            Content: Content-Type: application/json;charset=UTF-8
             Content-Length: 15

### •Error Response:
	Code: HTTP/1.1 404 
	Content-Type: application/json;charset=UTF-8
	Transfer-Encoding: chunked
	Date: Tue, 31 Mar 2020 21:35:16 GMT	
	{"timestamp":"2020-03-31T21:35:16.041+0000","status":404,"error":"Not Found","message":"No message available","path":"/updateOfferRequest"}

### •Sample Call:

$ curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"quantity\": \"1\",\"itemID\": \"1\",\"personID\": \"1\"}" "http://localhost:8080/updateOfferRequest"

HTTP/1.1 200 

Content-Type: application/json;charset=UTF-8

Content-Length: 15

Date: Tue, 31 Mar 2020 22:11:01 GMT










