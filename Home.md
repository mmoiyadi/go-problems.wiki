Welcome to the go-problems wiki!

# React
## Instructions
Implement a basic reactive system.

Reactive programming is a programming paradigm that focuses on how values are computed in terms of each other to allow a change to one value to automatically propagate to other values, like in a spreadsheet.

Implement a basic reactive system with cells with settable values ("input" cells) and cells with values computed in terms of other cells ("compute" cells). Implement updates so that when an input value is changed, values propagate to reach a new stable system state.

In addition, compute cells should allow for registering change notification callbacks. Call a cell’s callbacks when the cell’s value in a new stable state has changed from the previous stable state.

# Bank Account
## Instructions
Simulate a bank account supporting opening/closing, withdrawals, and deposits of money. Watch out for concurrent transactions!

A bank account can be accessed in multiple ways. Clients can make deposits and withdrawals using the internet, mobile phones, etc. Shops can charge against the account.

Create an account that can be accessed from multiple threads/processes (terminology depends on your programming language).

It should be possible to close an account; operations against a closed account must fail.

### Instructions
Run the test file, and fix each of the errors in turn. When you get the first test to pass, go to the first pending or skipped test, and make that pass as well. When all of the tests are passing, feel free to submit.

Remember that passing code is just the first step. The goal is to work towards a solution that is as readable and expressive as you can make it.

### Implementation Notes
#### Opening an account
An account can be opened. On opening, its initial balance should not be negative. If a negative balance is given to the Open function, nil must be returned, otherwise the newly created account must be returned.

#### Closing an account
An account can be closed. When closing an account, the Close method must return the balance the account has and a boolean true indicating the account was closed successfully. Closing an account does not succeed if the account is already closed. When an account is closed, its balance must be set to 0.

#### Getting the account balance
The Balance method allows a user to check the current balance of an account. It must return the balance of the account and a boolean indicating if the operation succeeded. Checking the balance only doesn't succeed if the account is closed.

#### Deposits / Withrawals
Deposits and withdrawals are both handled by the Deposit method. If the argument given to the method is a positive amount, then that amount of money must be deposited in the account. If the amount given is negative, that amount of money must be withdrawn from the account. If the account is closed, its balance must not be modified.

Deposit returns the new balance of the account and a boolean that indicates if the operation succeeded. Deposit must fail if the account is closed or if there is not enough money to withdraw from the account.

### Testing
The tests will execute some operations concurrently. You should strive to ensure that operations on the Account leave it in a consistent state. For example: multiple goroutines may be depositing and withdrawing money simultaneously, two withdrawals occurring concurrently should not be able to bring the balance into the negative.

When working locally, you can test that your code handles concurrency properly and does not introduce data races, run tests with -race flag on.

```$ cd exercism/project/directory/go/bank-account```

```$ go test -race```

# Simple Linked List
## Instructions
Write a simple linked list implementation that uses Elements and a List.

The linked list is a fundamental data structure in computer science, often used in the implementation of other data structures. They're pervasive in functional programming languages, such as Clojure, Erlang, or Haskell, but far less common in imperative languages such as Ruby or Python.

The simplest kind of linked list is a singly linked list. Each element in the list contains data and a "next" field pointing to the next element in the list of elements.

This variant of linked lists is often used to represent sequences or push-down stacks (also called a LIFO stack; Last In, First Out).

As a first take, lets create a singly linked list to contain the range (1..10), and provide functions to reverse a linked list and convert to and from arrays.

When implementing this in a language with built-in linked lists, implement your own abstract data type.

# Queen Attack
## Instructions
Given the position of two queens on a chess board, indicate whether or not they are positioned so that they can attack each other.

In the game of chess, a queen can attack pieces which are on the same row, column, or diagonal.

A chessboard can be represented by an 8 by 8 array.

So if you are told the white queen is at c5 (zero-indexed at column 2, row 3) and the black queen at f2 (zero-indexed at column 5, row 6), then you know that the set-up is like so:

|   | a | b | c | d | e | f | g | h |
| - | - | - | - | - | - | - | - | - |
| 8 | _ | _ | _ | _ | _ | _ | _ | _ | 
| 7 | _ | _ | _ | _ | _ | _ | _ | _ |
| 6 | _ | _ | _ | _ | _ | _ | _ | _ |
| 5 | _ | _ | W | _ | _ | _ | _ | _ |
| 4 | _ | _ | _ | _ | _ | _ | _ | _ |
| 3 | _ | _ | _ | _ | _ | _ | _ | _ |
| 2 | _ | _ | _ | _ | _ | B | _ | _ |
| 1 | _ | _ | _ | _ | _ | _ | _ | _ |
  
You are also be able to answer whether the queens can attack each other. In this case, that answer would be yes, they can, because both pieces share a diagonal.

# Parallel Letter Frequency
## Instructions
Count the frequency of letters in texts using parallel computation.

Parallelism is about doing things in parallel that can also be done sequentially. A common example is counting the frequency of letters. Create a function that returns the total frequency of each letter in a list of texts and that employs parallelism.

# Grade School
## Instructions
Given students' names along with the grade that they are in, create a roster for the school.

In the end, you should be able to:

Add a student's name to the roster for a grade
"Add Jim to grade 2."
"OK."
Get a list of all students enrolled in a grade
"Which students are in grade 2?"
"We've only got Jim just now."
Get a sorted list of all students in all grades. Grades should sort as 1, 2, 3, etc., and students within a grade should be sorted alphabetically by name.
"Who all is enrolled in school right now?"
"Let me think. We have Anna, Barb, and Charlie in grade 1, Alex, Peter, and Zoe in grade 2 and Jim in grade 5. So the answer is: Anna, Barb, Charlie, Alex, Peter, Zoe and Jim"
Note that all our students only have one name. (It's a small town, what do you want?)

# Error Handling 
## Instructions
Implement various kinds of error handling and resource management.

An important point of programming is how to handle errors and close resources even if errors occur.

If you are new to Go errors or panics we recommend reading [the documentation on these topics](https://blog.golang.org/defer-panic-and-recover) first for context.

In this exercise you will be required to define a function Use(o ResourceOpener, input string) error that opens a resource, calls Frob(input) on the result resource and then closes that resource (in all cases). Your function should properly handle errors and panics.

ResourceOpener o will be a function you may invoke directly o() in an attempt to "open" the resource. It returns a Resource and error value in the [idiomatic Go fashion](https://blog.golang.org/error-handling-and-go):

See the [common.go](https://exercism.org/tracks/go/exercises/error-handling/common.go) file for the definitions of Resource, ResourceOpener, FrobError and TransientError. You will define your solution to be in the same package as [common.go](https://exercism.org/tracks/go/exercises/error-handling/common.go) and [error_handling_test.go](https://exercism.org/tracks/go/exercises/error-handling/error_handling_test.go): "erratum". This will make those types available for use in your solution.

There will be a few places in your Use function where errors may occur:

Invoking the ResourceOpener function passed into Use as the first parameter, it may fail with an error of type TransientError, if so keep trying to open the resource. If it is some other sort of error, return it from your Use function.

Calling the Frob function on the Resource returned from the ResourceOpener function, it may panic with a FrobError (or another type of error). If it is indeed a FrobError you will have to call the Resource's Defrob function using the panic FrobError's .defrobTag variable as input to the Defrob function. Either way Use should return the error.

Also note: if the Resource was opened successfully make sure to call its Close function exactly once no matter what (even if errors have occurred).

Testing for specific error types may be performed by [type assertions](https://golang.org/ref/spec#Type_assertions). You may also need to look at [named return values](https://blog.golang.org/defer-panic-and-recover) as a helpful way to return error information from panic recovery.


