# How do I make a computation return multiple things?
This is possible but this is hard to understand so we advise against it.

In general: if you want to calculate multiple things create a separate computation for each thing.

# Can I use the result of one computation from another?
No, we don't support this.

This is a common question. An example is when you want to have a total _and_ an average for a couple of fields. To calculate the average you also need the total. Ideally you would use the total computation inside of the average, but this is currently not supported.

Although this is currently _technically_ possible we don't support it so the fact that it works now is no guarantee that it will keep working. If you release a piece of content that uses this, that content may stop working at any time and you don't want that.

# Why is my computation not working?
"Not working" is very general. It's better to say something like:

* none of my computations are giving a result
* a specific computation is not giving a result
* a specific computation is not giving the expected result

If you have this problem you can take the following steps, and for every step check if you get the output you expect.

* save what you have now in a separate file (use your JavaScript editor for this)
* put your computation in http://jshint.com/ and fix any "complaints" it has
* improve the layout of your computation
* now make the problem smaller: create a new piece of content with only the fields you need and only the one computation that is not working
* now make the problem even smaller (divide and conquer); halfway in the computation return what you have at that moment and comment out the rest of the computation. If the computation now returns the value that you expect you know the problem is in the second half. If the computation returns a value you don't expect the problem will be in the first half (there can still be other problems in the second half of course).
* keep dividing until you find the line that is causing the problem
* if you don't understand the problem, use Google
* if that doesn't help then ask someone to help you

# JSHint tells me there's an error at line X but that line looks good, what's wrong?
Most of the time when JSHint reports an error and there's nothing wrong with the line reported the problem is in the lines before it. This can be one line up (when you forget a semicolon for example) or a bunch of lines up (when you forgot a curly brace for example).

# I don't understand the error
**Read the error carefully**, really try to understand each word and the relation between them. These errors can definitely be puzzling sometimes, but they can definitely help you fix your problem.

# Common JavaScript error values

You may get some of the following values when you console.log() a variable. 

## undefined
This is a very common one. You can get this when you console.log() a variable that has been initialized but does not have a value.

    var foo; // initialized
    console.log(foo);  // undefined

## NaN
This means "Not A Number". 
https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/NaN

## typeof
It's quite common to mix up the types of a variable. When you have a string instead of a number. To check the "type" of a variable you can use JavaScript's "typeof".

    var foo;
    foo = 3;
    console.log(typeof foo);

# What does the error "implied globals" mean?
This error is given when a variable name is used but never initialized.

    var computations = {
        animal_liking_total:function(data){
            // No initialization of total.
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        }
    };

The solution is to initialize the variable using

    var total;

# What does the error "Unknown computation API" mean?
This error does not give you a lot of information. It does tell you that the JavaScript itself is valid, so there are no missing braces or semicolons. The problem is basically that the computation "machine" cannot use this computation.

The solution here is to make the problem smaller.