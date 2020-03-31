Welcome to the spring-boot-barter-app wiki!

1.Print All Users

Returns all user records in user_info  table.

•URL: /printAllUsers

•Method: GET

•URL Params: None

•Data Params: None

•Success Response:
	Code: 200
     Content: SELECT * from user_info:
	id, firstName, lastName, addr, phone, email, createdAt

•Error Response:
	Code: 404 NOT FOUND
     Content: {"timestamp":"","status":404,"error":"Not Found","message":"No message available","path":"/ printAllUsers"}

•Sample Call:
$ curl  http://localhost:8080/printAllUsers
SELECT * from user_info:
id, FirstName, LastName, Address, Phone, Email, Created At
1, John, Doe, 123 Main St., 123456, johndoe@gmail.com, 2020-03-30 17:19:24.0



