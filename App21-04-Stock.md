# App21-04: Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs) and use this [IntelliJ Template Repository](https://github.com/BNU-CO452/IJ-App214-stock/tree/master)

![IJ Image](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IntelliJ_IDEA2.jpg)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **StockDemo**, **ProductList** and **Product** classes from App03 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is used to provide test data in the form of a list of 10 products.  Please use "Add class from file" in BlueJ to copy those classes from App21-03-products into the App21-04-stock folder and then restart BlueJ if you are using it.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/classes.jpg)
## My window design
![Window design](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/window.png)
## Requirements
### "Running" a Java Program 
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
![Program Heading](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/menu.jpg) 
  
Most methods accessed by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.

### Basic Requirements - User Menu

The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application
![Testing stage 1 basic requirements Image](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%201a.png)
![Testing stage 1 basic requirements Image](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%201b.png)
[Basic Requirements - User Menu - Tests 1 to 4.txt](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/Testing%20stage%201a%2Cb%20with%20basic%20requirements.txt)

### Main Requirements

Once the basic menu is working then extend the menu to offer the following additional features.  
You may want to use the **StockDemo** class to add more products to the stock to make testing easier.

1. **Remove** find a product by id and remove it from stock list.
2. **Buy** a quantity of product (between 1 and 10)
3. **Sell** a quantity of product (between 1 and 10)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Quit** the application 
 
## My Main Requirements screenshots and terminal window :

1. **Remove** find a product by id and remove it from stock list.
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202a.png)
2. **Buy** a quantity of product (between 1 and 10)
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202b.png)
3. **Sell** a quantity of product (between 1 and 10)
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202c.png)
4. **Print** all the products in stock
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202d.png)
5. **Search** and print a list of products based on part of the product name
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202e.png)
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Quit** the application  
![Main Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202f.png)

[Main Requirements terminal window steps 1-4](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/new%20ts2-2.txt)

[Main Requirements terminal window steps 5-7](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/new-ts%202-3.txt)

### Advanced Requirements
1. **Re-Stock** Re-stock all the low stock items up to a set minimum level
![Advanced Requirements photo](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202g.png)
[Advanced Requirements terminal window](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/new-advanced.txt)
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/App04%20-%20Use%20Case%20Diagram.jpg)

### UML: Class Diagram (10 marks)

#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Class%20Diagram1.jpg)   
## Testing

### Black Box Testing (10 marks)

*The student must complete the following black box tests.  The actual product name and id can be changed*

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed | 10 Products printed | -|
| 02 | Quit App | "quit" | Application ends | Application ends |- |
| 03 | Add Product | "add", new ID and name | Product added | Product added |- |
| 04 | Add Product | "add", existing ID | Error Message | Product with the same id added again | Should be used method which checking already existed id|
| 05 | Remove Product | "remove", existing ID | Product Removed |Product removed  |- |
| 06 | Remove Product | "remove", non-existing ID | Error Message | Error Message |Error message, because I used method checking existing product|
| 07 | Buy Product | "buy", id = 100, amount = 4 | Stock increased by 4 |  Stock increased by 4| -|
| 08 | Sell Product | "sell", id = 100, amount = 4 | Stock decreased by 4 | Stock decreased by 4|- |
| 09 | Search Products | "search", name = "Oppo" | Products that match "Oppo" | Product that match "Oppo" |- |
| 10 | Low stock Products | "low stock", quantity = 1 | List of low stock products | list of low stock products  | -|
| 11 | Re-stock Products | "re-stock", quantity = 1 | List of products re-stocked | list of product re-stocked by 1 |- |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 4.txt](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/Testing%20stage%202%20-%20main%20requirements%20steps%201-4.txt) 
                                                                                                                                                             
[Tests 5 to 7.txt](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/Testing%20Stage%202%20advanced%20requirements%205-7.txt) 
  
[Tests 7 to 10.txt](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202%20main%207-10.txt) 

[Tests advanced re-stock 11.txt](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app214-stock/tests/testing%20stage%202%20advadnced%20restock.txt) 

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
1. No graphical user interface, With a graphical interface App, will look more representative and convincingly for users.
2. The App4 in the future may include prices of products and returns of products.
3. Should be more details of products e.g delivery, photos, reviews.
4. The App does not save activities and selected options for example in other documents (like print, buy, re-stock etc.) - only in the terminal window.
5. Finding a solution to broadcasting ID, without repeating and searching for empty numbers.