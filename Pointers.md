Intro:

Pointers are certainly one of the more intimidatng aspects of C/C++, especially for newer programmers. In this library, I try to shield you from having to work with pointers as much as possible, but there are occasions where they are needed, so I am providing this guide to pointers within the context of the library. 

Pointer Basics:

You can skip this section if you are already familiar with pointers.

When you upload a program to a micro-controller, you are storing the program in it's memory. This includes all the programs variables, and any that may be created as the program runs. These variables all have an address that tells the program where the variable is actually stored in the memory. So when the program asks for the value of a variable, it's actually asking to read the value of memory at the address of the variable. For most variables the address is the variable's name. 

For example, think of a house as a program/micro-controller (for this example it's easier to think of them as one and the same). Inside the house are various items, like furniture, books, etc. These are our variables. I might ask you to tell me the color of the couch in the living room on the ground floor. The couch's color is value, while its physical location is its memory address. 

Pointers are variables that store the memory address of another variable. In the previous example a pointer would be a note telling you the location of the couch. To use the pointer, I'd ask you to tell me the color of the couch listed on the note. 

Pointers also allow you to change the variable they're pointing at. I could ask you to clean the pillows on the couch, or move it around, for example.

Pointers come in two flavors, the Address-of Operator (&) and Dereference operator (*). 

A pointer using the Address-of Operator (&) will have the value of the address itself.

For Example:

`foo = &bar;` will set the value of `foo` to the address of `bar`. Using the house example, it's like copying the couch note. 

A pointer using the Dereference operator (*) stores the value at the address.

For Example:

`foo = *bar;` will set `foo` equal to the value pointed to by `bar`. Using the house example, it's like copying the color of the couch.

Combining these allows you to store variables remotely using pointers:

For Example:

          myVar = 10;
          *ptr = &myVar;

If we output `*ptr` we get 10, but critically, because `ptr` is tied to the address of `myVar`, if `myVar` is changed, the value of *ptr also changes.
Returning to the house example, if the couch color is changed, and I ask you to use the note, then you'll report the changed couch color. 

Not only that, but you can use the pointer to change the value of myVar:

`*ptr = 20;` 

Will change the value of myVar to 20. In the house example, I can ask you to change the color of the couch on the note (assuming you can do that!)

This is even more useful in the case of arrays:

For example, say we have an array:

`myArray[3] = {1, 2, 3};`

If we want to pass this array to function like `myFunt(myArray)`, we'd need to copy the whole array into the function. Not only is this slow, and a waste of memory to store the copy, it also prevents you from changing the original array, because you only have a local copy. 

Instead, if create a pointer to the array, and pass it to the function:

      *ptr = &myArray;
       myFunct(ptr); 

We can not access and change the array from the function. In Arduino, this would look like:

To read a value:
     myVar = *ptr[0]; 
Where [0] indicates the value of the array at the 0th index.

To write a value:
     *ptr[0] = 5; 
Would set the 0th array index to 5.

Pointers are always typed to match what they're pointing at. This tells the how to read what at the pointer's address. 

Common Bugs:

Common Pointer Usage in This Library: