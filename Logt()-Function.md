## Info
So, to make it easier to track what's going on, I added a feature known as Logt(), what it does is pretty simple! It's a function that accepts only 2 parameter.
> This function uses "fstream" library.

***

## Syntax:
`logt(MyString, MyFileNameString);`

***

## Use of it
You can use it to log what's going on to a local file.
You'll need to specify a FileName or use default "latest.txt" name.
Specified name should contain a file extension too, you can do it like this:
` 
string filename; 
cin >> filename; 
string file_ext; 
cin >> file_ext; 
filename = filename + "." + file_ext; 
`
And then send it to Frax.

MyString part could be a text, number or whatever.