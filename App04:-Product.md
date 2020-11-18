# App04: Product Stock Control
## Description
The applications are used to keep track of the quantity of a set of products that are bought and sold.
Each product must contain a name, and id and the quantity currently in stock.

## Requirements
The application must simulate the following features

1. Add any number of new products to a stock list
2. Accept delivery of various quantities of existing products
3. Sell quantities of products from stock
4. Rename a product from the stock list based on ID
5. Remove a product from the stock list based on ID
6. Print a list of all products and their stock levels
7. Print a list of products based on part of the product name
8. Print a list of products whose stock levels are low
9. The program must use an ArrayList so that there is no limit to how many products can be added to stock. There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.
10. For testing purposes at add 10 products, deliver 10 products and sell at least 10 products in the stock list. Make sure that errors messages will be displayed if a user tries to sell more of a product that is in stock or if they try to find a product that does not exist.

## Testing
You must create a StockManager object that can be called stock, or manager. Then create a StockDemo object called demo and pass it the stock object as shown below

Passing stock to the demo object
Passing stock to the demo

Printing all the stock
Printing All Projects

## Design
![](https://cdn.discordapp.com/attachments/670992156063825930/777160465906008134/unknown.png)
## Class Diagram

## UML Design

## Testing
[Product Testing](https://github.com/Jamman65/James_Owen-BlueJ-Apps/blob/master/products/product%20testing.txt)
## Evaluation
1. The program can add a number of products to a stock list using the add product function on the stock manager for any products that have been created.
2. The program can accept a delivery of products with different quantities to update stock
3. The products can be sold from the stock list to leave the stock quantity with 0
4. The products can be renamed with the valid product ID
5. A product can be removed with the valid product ID
6. All of the products can be printed with their stock levels 
7. Any products that are low stock can be printed to show the user
8. The stock demo goes through the whole program where it shows delivering products, selling products, renaming products, printing products, removing products, printing low stock products and showing what happens if the entered product ID doesn't exist in the stock list.
