#### If you haven't yet, please see [Using ariEngine Modifications](https://github.com/Ashleyz4/ariEngine/wiki/Using-ariEngine-Modifications) before attempting this

___

In your script you'll have to create an input by using the Input <br/>
To do this, in your main function add the following:
```javascript
Input.onKeyPressed("A", new Runnable(function() {
    Console.log("A pressed");
}));
```

In this code you can do anything you want once press the input `A` <br/>
To change this into releasing simply change the code as follows:
```javascript
Input.onKeyReleased("A", new Runnable(function() {
    Console.log("A released");
}));
```

###### If you're curious how this works in Java, it's adding to an array of other inputs, so once you press one it's using the Runnable and running it

___

### Mouse stuff
The same can be done for mouse wheel up and mouse wheel down by the following:
```javascript
Input.onMouseWheelUp(new Runnable(function() {
    Console.log("up");
}));
Input.onMouseWheelDown(new Runnable(function() {
    Console.log("down");
}));
```