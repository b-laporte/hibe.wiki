# Hibe - Immutable data without pain

hibe is library to create immutable data objects through a 'mutable' api

Core concepts are explained in the main [readme](../..) file. The present pages give a more detailed presentation of the APIs exposed to the developers

## General helper functions

### ``` function isMutating(d:any): boolean```
Tell if an object is being mutated
```js
@Dataset
class TestNode {
    @string() value;
}
let o = new TestNode();
console.log(isMutating(o)); // print false
o.value = "foo";
console.log(isMutating(o)); // print true
o = await mutationComplete(o);
console.log(isMutating(o)); // print false
```
