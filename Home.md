# Welcome to the ProductRegistration wiki!

## Code URL
https://github.com/nabdrazak/ProductRegistration

## Template Project
https://github.com/nabdrazak/ProductRegistrationTemplate/wiki

## Product Technologies
1) Spring Boot
2) Java 17
3) Slf4j
4) JUnit
5) Mockito
6) Static Data Structure

## Product Details
1) Server Port : 9009

## Functional Testing
1) Test Product using Postman
2) Main URL http://localhost:9009/products/
3) Functions
> [GET]
> [GET BY ID]
> [POST]
> [PUT]
> [DELETE]

## Type of Exceptions
1) Product Not Found Exception
2) Duplicate Id Exception

## Function Details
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

## Sample Data For Some Functions
1. Post
    `{"products":[{"id":"9","name":"Sticky Bean"},{"id":"10","name":"PineApples"}]}`
2. Put
    `{`
       ` "name":"Dragon Fruit"`
    `}`


## Test Functions With Postman
1) POST
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/2080832e-a44f-4c10-b6b8-4d6b54815a47)

2) POST [Duplicate ID]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/80c04040-06a6-494a-a38f-e8235fb5f646)

3) GET
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/656b751c-cf0b-47bd-9549-899231b08d44)

4) GET BY ID
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/a7302146-02b6-4a55-a3ca-1ff8875ea57d)

5) GET BY ID [Product not found]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/f799cb47-f640-42c7-8aea-f50933137c4e)

6) PUT [Successfully update Product]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/9a335442-e84e-4c15-84b5-bdf3350d279f)

7) PUT [Product not found]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/6d2b51b1-7f72-4fa1-8dc5-03cfb0bd519c)

8) DELETE [Successfully delete Product]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/83d188e7-58f5-4420-aa3a-df246df80035)

9) DELETE [Product not found]
![image](https://github.com/nabdrazak/ProductRegistration/assets/13074850/9aee4ea6-bb44-4175-9351-4565bf7b83d9)
