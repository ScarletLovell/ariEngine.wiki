#### If you haven't yet, please see [Using ariEngine Modifications](https://github.com/Ashleyz4/ariEngine/wiki/Using-ariEngine-Modifications) before attempting this

___

### Creating

Creating textures is kind of simple and easy, as it was made to be as simple as possible <br/>
Create a texture in your script like this:
```javascript
var texture = Textures.addTexture(1, "pathToYourFile.imageType")
```
1 is the ID of the created texture, you cannot create a create another texture on the ID of 1.

___

### Manipulation

You can also manipulate textures as you want by using the following:
```javascript
texture.setActive(true);
texture.setPosition(100, 100);
texture.setSize(150, 250);
texture.setDepth(0);
```

If you want to do something instantly with a texture, you can also do this:
```javascript
var texture = Textures.addTexture(1, "pathToYourTexture.imageType")
    .setActive(true)
    .setPosition(100, 100)
    .setSize(150, 250)
    .setDepth(0);
```

___

### Events

Textures also have events such as being hovered <br/>
If you want your texture to change upon hovering, then change back you can do something like this:
```javascript
var texture0 = "pathToYourTexture.imageType";
var texture1 = "pathToAnotherTexture.imageType";
texture.onHover(true /*This shows that it is being hovered*/, new Runnable(function() {
    texture.setTexture(texture1);
})).onHover(false /*This shows that it stopped being hovered*/, new Runnable(function() {
    texture.setTexture(texture0);
}));
```

Once done you should get a result like this: <br/>
![image](https://dl.dropboxusercontent.com/s/z9n69znuv89tyk0/2018-02-20_18-38-24.gif)