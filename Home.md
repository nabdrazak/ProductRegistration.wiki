Welcome to the ProductRegistration wiki!

Product Technologies
1) Spring Boot
2) Java 17
3) Slf4j
4) JUnit
5) Mockito

Server Port : 9009

Functional Testing
1) Test Product using Postman
2) Main URL http://localhost:9009/products/
3) Functions
> [GET]
> [GET BY ID]
> [POST]
> [PUT]
> [DELETE]

Type of Exceptions
1) Product Not Found Exception
2) Duplicate Id Exception

Function Details
1) GET
    Url  :  http://localhost:9009/products/
2) GET BY ID
    Url  :  http://localhost:9009/products/9
    Available Exceptions
        * Product Not Found Exception
3) POST
    Url  :  http://localhost:9009/products/
    Available Exceptions
        * Duplicate Id Exception
4) PUT
    Url  :  http://localhost:9009/products/9
    Available Exceptions
        * Product Not Found Exception
5) DELETE
    Url  :  http://localhost:9009/products/9
    Available Exceptions
        * Product Not Found Exception

Sample Data For Some Functions
1. Post
    `{"products":[{"id":"9","name":"Sticky Bean"},{"id":"10","name":"PineApples"}]}`
2. Put
    `{`
       ` "name":"Dragon Fruit"`
    `}`


Test At Postman
1) GET
    
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/2080832e-a44f-4c10-b6b8-4d6b54815a47)

2) GET BY ID
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/a7302146-02b6-4a55-a3ca-1ff8875ea57d)

3) POST
