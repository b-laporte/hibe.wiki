
List of decorators that can be used on hibe datasets:

## @Dataset
Class decorator to declare a class as a dataset
```js
import { Dataset, string } from "../hibe";
@Dataset
class Greeting {
    @string() message = "hello";
}
```

## @string(), @object(), @number(), @boolean()
Property decorators to describe simple type properties
- @string() to store string properties - default value will be ""
- @number() to store number properties -  default value will be 0
- @boolean() to store boolean properties -  default value will be false
- @object() to store object properties - default value will be null

Note: internal properties of the @object reference will not be tracked. This especially handy to hold read-only data (e.g. a large JSON response)
```js
@Dataset
class ServerResponse {
    @boolean() isValid;
    @string() errorMessage;
    @object() data;
}
```

## @dataset()
Property decorator to describe a property that is also a Dataset. It has 2 arguments
. first: the Dataset constructor or a factory function [mandatory]
. second: a boolean indicating if an object should be automatically created on first get() [optional - default: false]

```js
@Dataset
class LinkedListNode {
    @string() value;
    @dataset(TestNode) next: LinkedListNode; 
    // note: for list or dictionary of nodes cf. hList or hDictionary factories
}
```

## @computed()
Property getter decorator to describe a computed property. The getter will only be called if its dependencies have changed (they will be automatically calculated any time the property is computed) - otherwise the previous memoized value will be returned

```js
@Dataset
export class ArrTestNode {
    @string() name = "no name";
    @dataset(hList(TestNode)) list: List<TestNode>;

    @computed() get listLength() {
        processLengthCounter++;
        if (!this.list) return 0;
        return this.list.length;
    }
}
```