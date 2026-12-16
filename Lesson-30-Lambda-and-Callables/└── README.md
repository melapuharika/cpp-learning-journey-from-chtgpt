### topics
Lambda Expressions
Lambda Syntax
Capture by Value
Capture by Reference
Mixed Capture
Generic Lambda
Mutable Lambda
Lambda Return Type
Lambda as Callable
Function Objects
std::function
std::bind

### topic 1
1. Introduction to Lambda Expressions in C++

What is a Lambda Expression?

A Lambda Expression is an anonymous function in C++.

Anonymous means a function without a name.

We use Lambda Expressions to write small functions directly where they are needed without defining a separate function.

Why do we use Lambda Expressions?

1. To write small functions easily.
2. To avoid creating separate functions for simple tasks.
3. To make code shorter and cleaner.
4. To perform operations directly inside a program.

Basic Syntax

[capture](parameters) {
    // Statements
};

Simple Example

#include <iostream>
using namespace std;

int main()
{
    auto greet = []() {
        cout << "Hello World!";
    };

    greet();

    return 0;
}

Output

Hello World!

Explanation

1. "auto" automatically identifies the variable's type.
2. "greet" is the variable that stores the Lambda Expression.
3. "[]" is called the capture clause.
4. "()" represents the parameters.
5. "{}" contains the statements to execute.
6. "greet()" calls the Lambda Expression.

Important Points

- Lambda Expressions are anonymous functions.
- They are introduced in C++11.
- They can be stored in variables using "auto".
- They can accept parameters.
- They can return values.
- They are useful for writing short and simple operations.

Conclusion

Lambda Expressions allow us to write small anonymous functions directly inside our C++ programs, making code simpler and more readable.
