Problem statement
The campus cafe keeps track of its products on paper. Build a console program that lets a staff member add products, see them, and answer simple questions about the stock. The program keeps showing a menu until the user chooses to exit.

Each product has a name (String), a price (double) and a quantity (int). Your program must:

Show a menu and keep running until the user chooses 0 (Exit).

Add a product, rejecting a price of 0 or less and a negative quantity with an error message.

Display all products, numbered from 1, or a message if there are none.

Calculate the total value of the stock (price × quantity for every product).

Calculate the average price, shown exactly and also rounded down.

Restock a product by its number, and duplicate a product using a copy constructor.

Count how many Product objects were created, using one static variable.

Learning objectives
Each part of the brief maps to a topic from class, so you can revise as you go.





Step-by-step tasks

Work in order and run your code after every step. Each step ends with a checkpoint to confirm it works.

Set up the project.

Create a project or folder cafe_inventory with two files, Product.java and Main.java.

Paste the starter code into the matching files.

Checkpoint: running Main shows the menu; entering 0 prints Goodbye! and Products created in total: 0.

Warm-up: predict, then run.

Create Warmup.java from the starter code below. On paper, write what you think it prints.

Run it and compare. Keep both versions for the README.

Checkpoint: you can explain every line of the output, including why one number is not what you expected.

Complete the Product class.

Finish the copy constructor: copy the three fields from other and increase totalProducts.

Write stockValue() to return price * quantity.

Write display() to print one line such as Samosa | Rs 15.0 | qty 20.

Checkpoint: in a temporary main, create p1 = new Product("Tea", 10.5, 5) and p2 = new Product(p1), then set p2.name = "Coffee". p1 must still be Tea, and Product.totalProducts must be 2.

Menu option 1: add a product.

Inside case 1, add an if / else: if price <= 0 or quantity < 0, print an error message.

If the array is full (count is 10), print a message instead. Otherwise create the product with the parameterized constructor, store it at products[count] and increase count.

Checkpoint: adding Samosa, 15, 20 works. Adding a product with price -5 prints the error, and it is not counted in Product.totalProducts.

Menu options 2 and 3: display and total.

Option 2: if count is 0 print a message, otherwise use a for loop from 0 to count - 1 to print each product with its number (1, 2, 3, ...).

Option 3: use a for loop to add up stockValue() in a local double variable, then print it. Print a message if count is 0.

Checkpoint: with Samosa (15, 20) and Tea (10.5, 5), the total stock value is 352.5.

Menu option 4: average price with casting.

Add up all prices in a double and divide by count. The result must keep its decimal part.

Print the exact average, then print (int) average on a second line labelled "Rounded down".

Checkpoint: the same two products give 12.75 and 12.

Menu options 5 and 6: restock and duplicate.

Option 5: the input lines are given. Check that the number is between 1 and count and that the quantity is above 0, otherwise print an error. Otherwise use += on the product's quantity. Remember that product number 1 is index 0.

Option 6: the input lines are given. Create a copy of that product with the copy constructor, change the copy's name to name + " (copy)", store it at products[count] and increase count.

Checkpoint: restocking Tea by 10 gives 15. Duplicating Samosa adds Samosa (copy). Exiting now prints Products created in total: 3.

Test everything and write the README.

Run one full session that uses every menu option plus at least one invalid input, and save the console text as output.txt.

Answer the questions in the deliverables section in README.md.
