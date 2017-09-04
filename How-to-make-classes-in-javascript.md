#### Some good resources:
* [OOP and private members in JavaScript](http://www.crockford.com/javascript/private.html)
* [More info about functions](https://www.w3schools.com/js/js_function_definition.asp)
* [Anonymous functions](https://en.wikibooks.org/wiki/JavaScript/Anonymous_functions)
* [Closures in JavaScript](http://www.javascriptkit.com/javatutors/closures.shtml)
* [Classes and inheritance (new feature introduced in ECMA2015)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

#### My example:
```javascript
var globalVar = "myGlobalVar";

//note: the () around the function is just to distinguish it from a normal declaration
var Test = /**@class*/ (function () {
    function Test(){
        this._is = true;
    }
    Test.prototype.SetIs = function (is) {
        this._is = is;
    };
    Test.prototype.getVar = function(){return globalVar};
    var privateFunc = function(){return false};
    var privateVar = false;
    return Test;
}()); // the () after the function(){...} immediately calls it, and assigns Test constructor to test.

var myTest = new Test();
console.log(myTest._is);
myTest.SetIs(false);
console.log(myTest._is);

console.log(Test.privateVar);
console.log(myTest.getVar());

console.log(typeof(myTest));

```