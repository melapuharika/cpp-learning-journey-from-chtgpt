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

### topic 2
2. Lambda Syntax in C++

What is Lambda Syntax?

Lambda Syntax is the structure used to write a Lambda Expression in C++.

A Lambda Expression contains different parts such as:

- Capture Clause
- Parameters
- Return Type
- Function Body

Basic Syntax

[capture](parameters) -> return_type {
    // Statements
};

Parts of Lambda Syntax

1. Capture Clause []

The capture clause is used to access variables from the surrounding scope inside a Lambda Expression.

Example:

[x]

2. Parameters ()

Parameters are used to pass values into a Lambda Expression.

Example:

[](int a, int b)

3. Return Type

The return type specifies what type of value the Lambda Expression returns.

Example:

[](int a, int b) -> int

4. Function Body {}

The function body contains the statements that are executed when the Lambda is called.

Example:

[]() {
    cout << "Hello";
}

Example Program

#include <iostream>
using namespace std;

int main()
{
    auto add = [](int a, int b) -> int {
        return a + b;
    };

    cout << add(10, 20);

    return 0;
}

Output

30

Explanation

1. "auto" automatically identifies the Lambda type.
2. "add" stores the Lambda Expression.
3. "[]" is the capture clause.
4. "(int a, int b)" accepts two integer values.
5. "-> int" specifies the return type.
6. "return a + b" returns the sum.
7. "add(10, 20)" calls the Lambda Expression.

Important Points

- Capture clause is written inside square brackets.
- Parameters are written inside parentheses.
- Return type is optional when the compiler can deduce it.
- Function body is written inside curly braces.
- Lambda Expressions can accept parameters and return values.

Conclusion

Lambda Syntax defines how to write anonymous functions in C++. Understanding each part helps us write and use Lambda Expressions correctly.
