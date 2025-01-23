## 1. What is dirty read and write?
  Dirty read and dirty write are concepts related to database transactions and concurrency control.

### **Dirty Read**
A dirty read occurs when a transaction reads data that has been modified by another transaction but has not yet been committed. If the modifying transaction rolls back, the data read by the first transaction becomes invalid or "dirty."

### **Example of Dirty Read:**
* **Transaction A** updates a row in the database but does not commit the change.
* **Transaction B** reads the updated value from the row.
* If Transaction A rolls back the update, the data read by Transaction B is no longer valid.

### **Problem:**
Dirty reads can cause inconsistencies because one transaction is acting on uncommitted changes made by another transaction.

### **Dirty Write**
A dirty write occurs when one transaction overwrites data that has been modified by another transaction but has not yet been committed. This can lead to data corruption if one of the transactions rolls back.

### **Example of Dirty Write:**
* **Transaction A** updates a row in the database but does not commit the change.
* **Transaction B** writes to the same row without considering Transaction A's changes.
* If either transaction rolls back, the resulting data may be inconsistent.

***

# 2) What are non-repeatbale read and phantom reads?

### **Non-repeatable Reads**
A non-repeatable read occurs when a transaction reads the same row of data multiple times and gets different values due to another concurrent transaction updating the data in between.

**Example:**
Transaction A starts and reads a row:
**sql:**
**SELECT balance FROM accounts WHERE account_id = 123;**
The balance is 100 when Transaction A reads it.

Transaction B starts and updates the same row:
**sql:**
**UPDATE accounts SET balance = 120 WHERE account_id = 123;**

Transaction A reads the same row again:
**sql:**
**SELECT balance FROM accounts WHERE account_id = 123;**

Now, the balance is 120 instead of 100 due to Transaction B's update.

In this case, **Transaction A saw different values for the same data, which is a non-repeatable read**. This can cause problems, as the data that was initially read is no longer valid.
