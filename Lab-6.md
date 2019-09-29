#              Advance Software Engineering, Course 5551 Lab Assignment 6
                                      
> ### NagaBabu Chilkuri(class id = 4) 

> ### Bharani Yellanki(class id = 27)

## Introduction :

### Objectives:

1. Apply what you have learned by creating a new CRUD API for Customers data with some fields like customer_id, customer_name, customer_email, etc. Create methods for adding a new customer, listing all the customers, updating a customer and deleting a customer

1. Perform the exercise using Yargs Module. 


## Implementation.

### Step-1 :

## Installation.

1. Installation of Node Js with the command ` brew install node.`

1. Install Express with the command ` npm install express --save.`

1. To create CRUD application Install lodash package with the command ` npm install lodash`. lodash package helps in javascript makes easier working with the Arrays, Numbers, Objects, and Strings and its methods for creating and manipulating values.

  Using npm:

     $ `npm -i g npm `

     $ ` npm i --save lodash ` 

 Yargs package helps to build interactive command-line tools, by parsing arguments.

  Using npm:

     $ `npm i yargs --save`


### Step-2:

Create a new customer project and add fs, yargs& lodash npm packages to perform CRUD operations and this app consists of a Customer_id, Customer_name, Customer_email data.

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%206.28.22%20AM.png)

Here, we are  Adding new Customers, Reading the Customer details and also Displaying all the Customers.

 
![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.51.01%20AM.png)

Here, We are Deleting and Updating the Customer details by calling them.

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.51.14%20AM.png)

### Step-3:

We'll create a basic CLI that takes in the commands like add, update, delete and list as parameters with details required and it performs the CRUD operations.

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.50.29%20AM.png)


### Step-4:

To display or get the data from JSON file following methods or functions are called.


![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.48.41%20AM.png)

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.49.43%20AM.png)


## Results:

> Adding and displaying the Customers details information.

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.23.37%20AM.png)

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.24.30%20AM.png)

> Removing the current customer details with Customer_Id:

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.24.59%20AM.png)

> Updating the Current Customer details with Customer_Id:

![](https://github.com/Nagu34/CSS551_Lab-6/blob/master/Screenshots/Screen%20Shot%202019-09-29%20at%204.25.19%20AM.png)


# Contributions:
 We both contributed equally and performed all CRUD operations individually.



# Conclusion.

Here, We successfully implemented the CRUD operations using yargs & lodash packages and its methods.

