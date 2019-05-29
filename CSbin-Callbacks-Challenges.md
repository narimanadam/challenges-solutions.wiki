## Challenge 1
Create a function addTwo that accepts one input and adds 2 to it.

#### Solution

```js
function addTwo(num) {
  return num + 2;
}

console.log(addTwo(3));
console.log(addTwo(10));
```

## Challenge 2
Create a function addS that accepts one input and adds an "s" to it.

#### Solution

```js
function addS(word) {
  return word + 's';
}

console.log(addS('pizza'));
console.log(addS('bagel'));
```

## Challenge 3
Create a function called map that takes two inputs:
an array of numbers (a list of numbers)
a 'callback' function - a function that is applied to each element of the array (inside of the function 'map')
Have map return a new array filled with numbers that are the result of using the 'callback' function on each element of the input array.
```js
map([1,2,3,4,5], multiplyByTwo); //-> [2,4,6,8,10]
multiplyByTwo(1); //-> 2
multiplyByTwo(2); //-> 4
```
#### Solution

```js
function map(array, callback) {
  var arr = [];

  for(let item of array) {
    arr.push(callback(item))
  }
  return arr;
}

console.log(map([1, 2, 3], addTwo));
```

## Challenge 4
The function forEach takes an array and a callback, and runs the callback on each element of the array. forEach does not return anything.

```js
var alphabet = '';
var letters = ['a', 'b', 'c', 'd'];
forEach(letters, function(char) {
  alphabet += char;
});
console.log(alphabet);   //prints 'abcd'
```
#### Solution

```js
function forEach(array, callback) {
  for(let item of array) {
    callback(item);
  }
}
```
