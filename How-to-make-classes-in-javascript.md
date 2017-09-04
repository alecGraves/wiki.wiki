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