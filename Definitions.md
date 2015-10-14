### Array

An array is a JavaScript variable type. An array contains a list of "things", those things can be either values (so numbers or strings) or they can be variables themselves.

More information: http://eloquentjavascript.net/04_data.html

An example:

    var example_array = [1, 2, 3, 4];

### Boolean logical operators

The boolean logical operators helps you make decisions:

    var sex = 'f';
    var age = 35;
    var result = 0;
    
    if (sex ==='f' && age >= 65 ) {
        result = 40;
    }

    if (age < 16 || age >= 65 ) {
        result = "You don't have to work.";
    }

### Bug

A bug is a mistake in the code. This can be a mistake like forgetting a semicolon that can lead to the code not working at all. It can also be a logical bug, where the code does work but it gives you an unexpected result. Bugs that give an unexpected result only some of the time are the hardest to find. Finding what the bug exactly is 80% of fixing it.

### Client side computation

When a computation is run immediately after a client clicks on an answer this is called "client side computation". The inverse is "server side computation".

### Coding standard

A coding standard is an agreed upon set of conventions on how code should be formatted. This agreement can be done by one person or everybody on a project.

<https://en.wikipedia.org/wiki/Coding_conventions>

### Computation
A computation is a piece of JavaScript that can do calculations with the answers a client gives.

### Conditional Content
Conditional content is a tool to show or hide certain parts of a document under the specified conditions.

### Graph

A graph is a visual representation of values over time. Graphs can be made for Monitoring and Diaries.

### If Else statement
A JavaScript if else statement allows you to make decisions in a program.

### JavaScript
JavaScript is a programming language.

### Linter
A linter helps in writing software by pointing out flaws in the code. Linters can be very precise and difficult to appease, which can be helpful.

A linter will not help you find good variable names, nor will it prevent logical bugs.

### Loops

A loop is a way for software to do the same thing a number of times without duplicating code.

### Object
A JavaScript object is 

### Negation
Negation is reversing the meaning of something. In JavaScript we can negate using the `!` character.

    True === !False

### Rescaling
Rescaling of questions is done when some questions are asked in an (by design) inverse way. This is commonly used in questionnaires. The negation is then afterwards reversed by "rescaling" the inversed questions.


### Server side computation
When a computation is run only when a client submits a document this is called "server side computation". The inverse is "client side computation".

### Syntax highlighting
When you're writing code and the code has colors this is syntax highlighting. Each color has a specific meaning. Syntax highlighting is used to make it easier for people to read code and scan for errors.

### Value-of Field
The value-of field allows you to display the answer of a certain question, or the result of a computation. This value can be any valid value (text, numerical etct).