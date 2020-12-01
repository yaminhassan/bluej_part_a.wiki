# App05: Product Stock Application (with console based UI)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

[ Application 5 code](https://github.com/yaminhassan/bluej_part_a/tree/master/app05-stock)
### UML:Case Diagram
![UML: Class Diagram](https://github.com/yaminhassan/bluej_part_a/blob/master/app05-stock/class_diagram_app5.jpg)
### UML Class Diagram
![UML: Case Diagram](https://github.com/yaminhassan/bluej_part_a/blob/master/app05-stock/Application_5.jpg)
### Terminal Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 555,<br/> Name = "Motorola Mobile razor" | Product added | Successful | Product sucessfuly added |
| 02 | Add Product | id = 501,<br/> Name = "Samsung Galaxy S20 FE" | Product added | Successful | Product sucessfuly added|
| 03 | Add Product | id = 502,<br/> Name = "Apple iPhone 12" | Product added | Successful | Product sucessfuly added|
| 04 | Add Product | id = 503,<br/> Name = "Apple iPhone 9" | Product added |Successful  | Product sucessfuly added|
| 05 | Add Product | id = 504,<br/> Name = "Motorola G9 Plus" | Product added |Successful  | Product sucessfuly added|
| 06 | Add Product<br/>(duplicate ID) | id = 555,<br/> name = "Motorola Mobile razor 10" | Error Message | Successful | error message and product did't added |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Successful  | Error message" Product can't be blank" |
| 08 | Remove Product | id = 555| Product removed | Successful | Product removed from stock|
| 09 | Remove Product<br/>(invalid ID) | id = 999| Error Message |Successful  |Please eneter valid product id |
| 10 | Print All Products | Print Chosen | 14 products listed |Successful  | all products printed|
| 11 | Deliver Product | id = 502,<br/> amount = 10 | quantity = 10 |Successful  | Products added to stock |
| 12 | Deliver Product<br/>(-ve amount) | id = 502,<br/>amount = -4 | Error Message | Successful |Please enetr positive value |
| 13 | Sell Product | id = 502,<br/> amount = 2 | quantity = 8 | Successful  | product sold and drop to 8|   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 8 | Successful |Please do not order more than stock level thanks the required amount: 10 is more than stock: 8 |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -5 | Error Message |Successful  | Please enetr positive number |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |Successful  | Samsung tv printed on terminal |
| 17 | Low Stock | amount = 3 | 13 Products Listed | Successful | 13 Products printed on terminal|
## Evaluation
* Stock manager provides access to the Stock ArrayList.
* The products can be stored to the demo class.
* The stock manager can create an array list of products.
* The Stock app gives user interface interaction with the user.
* The programme can't quit within another method.
