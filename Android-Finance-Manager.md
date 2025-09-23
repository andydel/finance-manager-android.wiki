## Introduction

This application is a simple Android application that is used to manage finance across multiple accounts.  Users can add new accounts from the home page - the accounts will be categorised as either Current or Savings and Investments.  The accounts will be listed in a scrollable list and the home page will have three separate tabs (each containing a separate tab):

1.  Current accounts - scrollable list of current accounts
2.  Savings and Investments - scrollable list of savings and investment accounts
3.  Debt - a scrollable list of debt accounts such as loans and credit card balances.


**Adding a new account**
There will be a link in the android menu to add a new account where users will specify the type of account as well as the currency, name and opening balance.

**Adding a new transaction**
A convenience link will appear on the home page that allows users to add a new transaction, there will be a dropdown to select the account but the default account will be selected in this list by default.  They will add the amount of the transaction, a category and whether it is income or an expense.

**Summary screen**
A summary screen that will display calculations as to total wealth based on the accounts.  This will include Current accounts balance (sum of all current accounts), savings and debt balance and debt balance.  There will also be a section which shows total investments vs total debt to give an overall picture of wealth.

This screen is accessed via an android standard menu

**Settings**
A list of settings such as profile and base currency choice.
This screen is accessed via an android standard menu

## Data Architecture
Tables in the SQLlite database:

**Accounts**
* id: int (auto incrememnting Primary Key)
* name: varchar
* icon: varchar (link to the icon to display)
* colour: varchar
* currency: varchar
* initial_balance: float
* user_id: int (Foreign key to the users table)

**User**
* id: int (auto incrementing Primary Key)
* name: varchar
* currency: int (Foreign key to the currency table)

**Currency**
* id: int (auto incrementing Primary Key)
* name: varchar
* symbol: varchar

**transactions**
* id: int (auto incrementing Primary Key)
* amount: float
* date: timestamp
* category: int (Foreign key to the categories table)
* account: int (Foreign key to the accounts table)

**Categories**
* id: int (auto incrementing Primary Key)
* name: varchar

## Application Architecture
The database will be accessed via an ORM used in Android applications called Room.

The current balance will be calculated by taking the account starting balance and then adding each transaction in order.
