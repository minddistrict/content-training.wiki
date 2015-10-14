When you're writing a big computation or have some other reason that you want a good debugging tool around your computation you can use the following solution. This setup allows you to display values of variables _inside_ of the computation. It also allows you to display multiple values. This is harder to do inside of the Minddistrict-platform.

# Install nodejs
You need to get nodejs (or some other non-browser JavaScript runtime environment) installed. You can find out how here: https://nodejs.org/en/

# Create a new JavaScript file
We're going to write a JavaScript file that nodejs will execute. As a test first just add:

    console.log("Hello world");

And save this as computation_tester.js.

To run this example:

    $ nodejs computation_tester.js

This should give you:

    Hello world

This shows that nodejs is installed properly and you can have it execute a file.
It's a good idea to run this JavaScript file each time you make a change so you know it keeps working. If there's a problem nodejs will report it.

# Add the computation to your file

Your file (computation_test.js) should now have the following (example) content.

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        }
    };

# Getting data for your computation.
To get data for your computations you can take the following steps:

1. fill out all the fields in your document
2. Press "Display" on the right bottom
3. Press the "Computation" tab on the top left
4. Scroll down.
5. You will see a JavaScript object like this

Example data:

    {
        'horses': 4,
        'cats': 2,
        'dogs': 0    
    }

# Add the data to your computation.
Now add this data to your file, it should look like this now:

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        }
    };

    var data;
    data = {
        'horses': 4,
        'cats': 2,
        'dogs': 0    
    };

# Putting the data into your computation
Now you want to give your computation the data:

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        }
    };

    var data;
    data = {
        'horses': 4,
        'cats': 2,
        'dogs': 0    
    };

    var result;
    result = computations['animal_liking'](data);

# See result
To see the result you can use the console.log function.

    console.log("a value");

You can also put variables in here:

    console.log(result);

The total example:

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        }
    };

    var data;
    data = {
        'horses': 4,
        'cats': 2,
        'dogs': 0    
    };

    var result;
    result = computations['animal_liking'](data);

    console.log(result);

This should give you "6" as a result.

# Debugging inside of the computation.
If you want to see the value of a variable _inside_ a computation you can do something like the following:

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            console.log("The value of total is " + total);
            total += data.horses;
            console.log("The value of total is " + total);
            total += data.cats;
            console.log("The value of total is " + total);
            total += data.dogs;
            console.log("The value of total is " + total);
            return total;
        }
    };

    var data;
    data = {
        'horses': 4,
        'cats': 2,
        'dogs': 0
    };

    var result;
    result = computations['animal_liking'](data);

    console.log(result);

This should result in the following output:

    The value of total is 0
    The value of total is 4
    The value of total is 6
    The value of total is 6
    6

# Multiple data objects.
If you want to test multiple inputs at once, just create a new data object and also feed that to your computation.

    var computations = {
        animal_liking:function(data){
            var total;
            total = 0;
            console.log("The value of total is " + total);
            total += data.horses;
            console.log("The value of total is " + total);
            total += data.cats;
            console.log("The value of total is " + total);
            total += data.dogs;
            console.log("The value of total is " + total);
            return total;
        }
    };

    var animal_liker_data;
    animal_liker_data = {
        'horses': 4,
        'cats': 4,
        'dogs': 4
    };

    var animal_hater_data;
    animal_hater_data = {
        'horses': 0,
        'cats': 0,
        'dogs': 0
    };

    var liker;
    liker = computations['animal_liking'](animal_liker_data);
    console.log(liker);

    var hater;
    hater = computations['animal_liking'](animal_hater_data);
    console.log(hater);

# Multiple computations.
If you have multiple computations that you want to execute you can do something like the following:

    var computations = {
        animal_liking_total:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return total;
        },
        animal_liking_average:function(data){
            var total;
            total = 0;
            total += data.horses;
            total += data.cats;
            total += data.dogs;
            return (total / 3).toFixed(2);
        }
    };

    var data;
    data = {
        'horses': 4,
        'cats': 2,
        'dogs': 1
    };

    var result;
    var computation;
    // Loop over all computations.
    for (computation in computations) {
        if (computations.hasOwnProperty(computation)) {
            // The computation variable now contains the string
            // "animal_liking_total" for example.
            result = computations[computation](data);
            console.log(result);
        }
    }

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
