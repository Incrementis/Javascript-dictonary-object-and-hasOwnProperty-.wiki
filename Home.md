# Welcome to the Javascript-dictonary-object-and-hasOwnProperty- wiki!

## Dictonary Object

The main chracteristics of dictonary object, it seems, are the key and value property. Even though Javascript 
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
    }
}

//Access
dictonaryObject.anyKeyName(1);//Outputs 2

//Another access
dictonaryObject["anyKeyName"](1); //Outputs 2 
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


STILL IN WORK!