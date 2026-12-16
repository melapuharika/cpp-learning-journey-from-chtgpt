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

### topic 3
3. Capture by Value in C++

What is Capture by Value?

Capture by Value means copying the value of an outside variable into a Lambda Expression.

The Lambda Expression works with its own copy of the variable.

If the original variable changes, the copied value inside the Lambda remains unchanged.

Syntax

[x]()
{
    // Statements
};

Here, "x" is captured by value.

Example Program

#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    auto display = [x]() {
        cout << "Value inside Lambda: " << x;
    };

    display();

    return 0;
}

Output

Value inside Lambda: 10

Another Example

#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    auto display = [x]() {
        cout << "Lambda value: " << x << endl;
    };

    x = 20;

    display();

    cout << "Original value: " << x;

    return 0;
}

Output

Lambda value: 10
Original value: 20

Explanation

1. First, we create a variable "x" with value 10.
2. "[x]" captures the variable by value.
3. The Lambda stores a copy of "x".
4. Later, the original variable changes to 20.
5. But the Lambda still has its copied value 10.
6. Therefore, both values are different.

Important Points

- Capture by Value copies the variable.
- Changes to the original variable do not affect the captured copy.
- The original variable remains unchanged by normal value capture.
- Capture by Value is written using "[variable_name]".
- By default, captured values cannot be modified inside the Lambda.

Conclusion

Capture by Value allows a Lambda Expression to use a copy of an outside variable. Changes to the original variable do not affect that copy.

### topic 4

4. Capture by Reference in C++

What is Capture by Reference?

Capture by Reference means accessing the original variable inside a Lambda Expression instead of creating a copy.

The Lambda Expression works directly with the original variable.

If the original variable changes, the Lambda can access the updated value.

Syntax

[&x]()
{
    // Statements
};

Here, "&x" means variable "x" is captured by reference.

Example Program

#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    auto display = [&x]() {
        cout << "Value inside Lambda: " << x;
    };

    display();

    return 0;
}

Output

Value inside Lambda: 10

Another Example

#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    auto display = [&x]() {
        x = 20;
    };

    display();

    cout << "Original value: " << x;

    return 0;
}

Output

Original value: 20

Explanation

1. First, we create a variable "x" with value 10.
2. "[&x]" captures the variable by reference.
3. The Lambda directly accesses the original variable.
4. Inside the Lambda, we change "x" to 20.
5. The original variable is also updated to 20.

Important Points

- Capture by Reference does not create a separate copy.
- It accesses the original variable.
- Changes inside the Lambda affect the original variable.
- It is represented using "&".
- The original variable must remain alive whenever the Lambda uses it.

Conclusion

Capture by Reference allows a Lambda Expression to access and modify the original variables directly.

Difference Between Capture by Value and Reference

Capture by Value| Capture by Reference
Creates a copy| Uses original variable
Uses "[x]"| Uses "[&x]"
Original value is not changed by the Lambda| Original value can be changed
Separate copy| Original variable


### topic 5

5. Mixed Capture in C++

What is Mixed Capture?

Mixed Capture means capturing variables using both Value and Reference in the same Lambda Expression.

Some variables are copied, while other variables are accessed directly.

Syntax

[x, &y]()
{
    // Statements
};

Here:

- "x" is captured by Value.
- "y" is captured by Reference.

Example Program

#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 20;

    auto display = [a, &b]() {
        cout << "Value of a: " << a << endl;

        b = 50;
        cout << "Value of b: " << b << endl;
    };

    display();

    cout << "Original a: " << a << endl;
    cout << "Original b: " << b << endl;

    return 0;
}

Output

Value of a: 10
Value of b: 50
Original a: 10
Original b: 50

Explanation

1. We create two variables "a = 10" and "b = 20".
2. "[a, &b]" captures two variables differently.
3. "a" is captured by Value, so a copy is created.
4. "b" is captured by Reference, so the original variable is accessed.
5. Inside Lambda, we change "b" to 50.
6. The original "b" also becomes 50.
7. The original "a" remains 10.

Different Mixed Capture Examples

Capture specific variables

[a, &b]

Capture all variables by Value

[=]

Capture all variables by Reference

[&]

Default Value with Reference

[=, &b]

Default Reference with Value

[&, a]

Important Points

- Mixed Capture combines Value and Reference capture.
- It allows different variables to be captured differently.
- Value capture creates a copy.
- Reference capture accesses the original variable.
- It provides flexibility when working with multiple variables.

Conclusion

Mixed Capture allows us to capture some variables by Value and other variables by Reference in a single Lambda Expression.
