# Using ariEngine Modifications

___

TypeScript should only be used in Visual Studio Code, unless you have IDE-TypeScript in Atom, and TypeScript only seems to half work in Atom, so if it doesn't work and you use Atom, I'm sorry. :(

TypeScript is a very valuable way that ariEngine uses modifications. <br/>
TypeScript also allows the user using it to catch syntax errors and exceptions in code. <br/>
If you choose not to use TypeScript, you also have the alternative of using normal .js files and alternative functions to find what you're looking for:
```javascript
var classes = Engine.getMethodsOfClass(object);
var super = Engine.getSuperClassOfClass(object);
```

To use TypeScript, include the following at the top of your code:
```javascript
/// <reference path='../index.d.ts'/>
```
This is assuming your code is at `content/javascript/scripts/`<br/>
You can find the full `index.d.ts` file [here](https://github.com/Ashleyz4/ariEngine/blob/master/Test/content/javascript/index.d.ts)

When finished you should be able to do something like this:
![TypeScript stuff](https://cdn.discordapp.com/attachments/368111357830365195/417830833773084693/unknown.png)

And that's pretty much it, your code will constantly be checked for errors and such, happy coding!