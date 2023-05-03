## Task 1 - Define Account data structure
Created F# type called account with accountNumber and balance fields. It is a record since each case doesn't have to be specified for each function. Records also structure information instead of just data. Functions for withdraw and deposit, along with a print member have been defined. They regard the starter account and update the mutable value of balance.

![Task_1](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/task_1.png)

## Task 2 - CheckAccount function
Created a function named CheckAccount and it uses an account as an argument. It produces an output depending on the balance the account has. I made 6 accounts that test some arbitrary values within each band.

![Task 2](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/task_2.png)

## Task 3 - Accounts list sequences
I made a list of the defined accounts in Task 2 and created two new lists that filter the balance of each account. Values are passed in to the list by specifying the original list in the List.filter() function, they are accepted or rejected if they meet the criteria e.g., balance is between 0 and below 50. Some print functions output the elements of the list though I couldn't seem to output just the account name, so each record is displayed to the console with the account number and balance.

![Task 3](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/task_3.png)

## Task 4 - DisplayTickets functions
I specified Ticket record and generated list data to iterate through that list and display information on each ticket. I defined a print function TicketPrint that writes the seat number and name of the customer out. I then pass this list to another function DisplayTickets that iterates through a specified list. I then passed the tickets list to the DisplayTickets function to call it.

I created a BookSeat function that requests the name of a customer and their seat number. It will assign these values to the attributes of a new record which I called newTicket. Since the data is mutable and the function is called again, it is possible to reassign a seat to a new customer in this way. 
   
I created two threads that can both access the BookSeat function. The data is locked with a reference value being evaluated each time the function is run so data can not be overwritten between threads. The current thread is put to sleep for 15 seconds to delay its execution, allowing the system to adjust resource usage.

![Task 4 part 1](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/task_4_p1.png)

![Task 4 part 2](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/task_4_p2.png)

## Screenshot
Screenshot of the code running in the console.

![Screenshot 1](https://github.com/ArbaazPatwari/CO561-Functional-Programming-2023/blob/master/Tests/tasks_running.png)