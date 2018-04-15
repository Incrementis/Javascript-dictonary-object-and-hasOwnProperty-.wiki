# Welcome to the Javascript-dictonary-object-and-hasOwnProperty- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-an-own-high-order-function-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-call-methods-with-call-/wiki)
***

## Dictonary Object

The main chracteristics of dictonary object, it seems, are the key and value properties. Even though Javascript 
**doesn`t** have a _**dictonary**_ type, it offers an _**object**_ type which has the same ability:

```javascript

var dictonaryObject =
{
    anyKeyName: "anyValue", //type "string"
    "anotherKey": 42        //type "number" (Key name can be string if wanted)
}

//Getting access to the objects value
dictonaryObject.anyKeyName;

//Another way for a value access
dictonaryObject["anotherKey"];
```

Also the object could contain functions and/or arrays as values. An example could look like as follows:

```javascript
var dictonaryObject =
{
    anyKeyName: function(a)
    {
        return (a + a);
    },
    List:[]
}

//Access
dictonaryObject.anyKeyName(1);//Outputs 2

//Another access
dictonaryObject["anyKeyName"](1);//Outputs 2 

//Push a string into the Array
dictonaryObject.List.push("Hello World");
//Outputs "Hello World"
dictonaryObject.List[0]

//or
dictonaryObject['List'].push("Second Hello"); 
//Outputs "Second Hello"
dictonaryObject.List[1]
```

## hasOwnProperty
Javascripts [_**hasOwnProperty**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty) method allows to verify the existence of an objects property as the following example shows:

```javascript
var dictonaryObject =
{
    anyKeyName: function(a)
    {
        return (a + a);
    }
};

//Outputs true
dictonaryObject.hasOwnProperty('anyKeyName');

//Outputs false
dictonaryObject.hasOwnProperty('World');
```

Javascript also allows to overwrite the objects _**hasOwnProperty**_ method:
```javascript
var dictonaryObject =
{
    anyKeyName: 1
};

//Overwriting
dictonaryObject.hasOwnProperty = "something else";

//TypeError: dictonaryObject.hasOwnProperty is not a function
dictonaryObject.hasOwnProperty('anyKeyName');
```

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" and after pressing the "_ACTIVATE_" button.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-dictonary-object-and-hasOwnProperty-/blob/master/wiki_images/Figure1.jpg)

* 🅱️ utton "_ACTIVATE_" activates the properties of the object, the corresponding inputs and the "_PROPERTIES_" button

* 🅱️ utton "_DESTROY_" destroys the ability to check the properties of the object by overwriting _**hasOwnProperty**_

* 🅱️ utton "_REPAIR_" restores the ability of _**hasOwnProperty**_

* 🅱️ utton "_PROPERTIES_" checks the existence of the objects properties


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.