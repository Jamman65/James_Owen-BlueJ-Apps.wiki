## App05: Product Stock Application (with console based UI)
Students need to take a copy of this wiki page for their documentation, See Wiki Documentation which has a link to a video demonstration

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench. It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the StockManager and Product classes from App04 and adds a user interface class StockApp and a Program class which can be used to run the application without having to create any objects first.

The InputReader class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

## Class Diagram
![](https://media.discordapp.net/attachments/670992156063825930/800799495281311754/unknown.png?width=650&height=676)

## Requirements
## Feature Stage 1 - User Output
The application should be a standard Java Application with a Program class and a main() method which can be used without creating a Program object. The main() method in the Program class should create a StockApp which can print out a simple heading with the name of the application and the author name (you). It should look something like what is shown below

## Program Heading
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make. Marks will be deducted for unclear or incomplete messages to the user.

## Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices. The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-

Add a new Product to stock list
Print all the products in stock
Quit the application
## Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features. You may want to use the StockDemo class to add more products to the stock to make testing easier.

Remove a product from stock list
Deliver a quantity of product (between 1 and 100)
Sell a quantity of product (between 1 and 100)
Print all the products in stock
Search and print a list of products based on part of the product name
Low Stock print a list of products whose stock levels are low (between 1 and 5)
Re-Stock Re-stock all the low stock items up to a set minimum level (between 1 and 10)
Quit the application
## Program Design
## UML: Use Case Diagram


## UML: Class Diagram (10 marks)
## Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code. Only the Standard Edition and above can create a class diagram from java code. So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.

Please watch this video How to Create Class and Use Case Diagrams using Visual Paradigm



## UML: Class Diagram

## Testing
## Black Box Testing (10 marks)
The student must complete the following black box tests. The actual product name and id can be changed
|         	|                              	|                                       	|                   	|               	|          	|
|---------	|------------------------------	|---------------------------------------	|-------------------	|---------------	|----------	|
| Test No 	|         Proposed Test        	|              Data Entered             	|  Expected Result  	| Actual Result 	| Comments 	|
| 01      	| Add Product                  	| id = 111, Name = "Samsung Galaxy S10" 	| Product added     	| Product Added 	|          	|
| 02      	| Add Product                  	| id = 112, Name = "Samsung Galaxy S20" 	| Product added     	| Product added               	|          	|
| 03      	| Add Product                  	| id = 113, Name = "Apple iPhone 11"    	| Product added     	| Product added               	|          	|
| 04      	| Add Product                  	| id = 114, Name = "Apple iPhone 12"    	| Product added     	| Product added               	|          	|
| 05      	| Add Product                  	| id = 115, Name = "Motorola G9 Plus"   	| Product added     	| Product added               	|          	|
| 06      	| Add Product (duplicate ID)   	| id = 103, name = "New Product"        	| Error Message     	| Error Message                	|          	|
| 07      	| Add Product (blank name)     	| id = 116, name = ""                   	| Error Message     	| Error Message                	|          	|
| 08      	| Remove Product               	| id = 113                              	| Product removed   	| Product removed                	|          	|
| 09      	| Remove Product (invalid ID)  	| id = 203                              	| Error Message     	| Error Message               	|          	|
| 10      	| Print All Products           	| Print Chosen                          	| 4 products listed 	| 14 products listed              	|          	|
| 11      	| Deliver Product              	| id = 112, amount = 8                  	| quantity = 8      	|  quantity = 8             	|          	|
| 12      	| Deliver Product (-ve amount) 	| id = 112, amount = -4                 	| Error Message     	|  Error             	|          	|
| 13      	| Sell Product                 	| id = 112, amount = 2                  	| quantity = 6      	|  quantity = 6             	|          	|
| 14      	| Sell Product (> stock)       	| id = 112, amount = 10                 	| quantity = 0      	|  quantity = 0              	|          	|
| 15      	| Sell Product (-ve quantity)  	| id = 112, quantity = -2               	| Error Message     	|  Error             	|          	|
| 16      	| Search Product               	| name = "Samsung"                      	| 2 Products Listed  	|  2 products listed             	|          	|
| 17      	| Low Stock                    	| amount = 2                            	| 6 Products Listed 	|  6 products listed             	|          	|

The student must provide a link to a text file recording (or recordings) of this testing from a terminal window

[Tests 1 to 7](https://github.com/Jamman65/James_Owen-BlueJ-Apps/blob/master/Stock/app05-stock/test%20part%201.txt)
[Tests 8 to 17](https://github.com/Jamman65/James_Owen-BlueJ-Apps/blob/master/Stock/app05-stock/test%20part%202.txt)

## Evaluation (10 Marks)
Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon

* Feature 1
* Feature 2
* Feature 3
* Feature 4
* Feature 5