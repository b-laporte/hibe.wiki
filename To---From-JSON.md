Hibe provides 2 powerful methods to create or convert datasets from or to JavaScript

## Create a dataset from a JavaScript object

Datasets can be created from JavaScript through the create function:
```function create<T>(c: Constructor<T> | Factory<T>, json?: Object): T ```
Examples:
```js
let tn = create(TestNode, { value: "v2", node: { value: "v3", node: { value: "v4" } } });
let l = create(hList(String), ["a", "b", null, "c", undefined, "d"]);
let d = create(hDictionary(TestNode), { a: { value: "a" }, c: { value: "c" } });
```

## Convert a dataset to a JavaScript object

Conversely datasets can be converted to JS throuth the convert2JS function:
```function convert2JS(d: any, converter?: JSConverter): any```
Examples:
```js
@Dataset 
class TestNode {
    @string() value = "v1";
    @dataset(TestNode, true) node: TestNode; 
    @dataset(TestNode) node2: TestNode | undefined | null; 
}
let tn1 = new TestNode(), tn2 = new TestNode(), tn3 = new TestNode();
tn2.value = "v2";
tn3.value = "v3";
tn1.node = tn2;
tn2.node = tn3;
tn2.node2 = tn3;

assert.deepEqual(convert2JS(tn1), {
    value: "v1",
    node: {
        value: "v2",
        node: { value: "v3" },
        node2: { value: "v3" }
    }
}, "convert2JS");
```
## Custom conversion
Convert2JS accepts a 2nd *converter* argument which allows to precisely define how the object should be converted
```js
export interface JSConversionContext {
    UNDEFINED: {},
    simpleTypeProps(): string[];
    datasetProps(): string[];
    getPropValue(propName): any;
    getDefaultConversion(): any;
    getPreviousConversion(): any;
}

export interface JSConverter {
    (obj: any, cc: JSConversionContext): any;
}
```
Example
```js
let tn1 = new TestNode(), tn2 = new TestNode(), tn3 = new TestNode();
tn2.value = "v2";
tn3.value = "v3";
tn1.node = tn2;
tn2.node = tn3;
tn2.node2 = tn3;

function c(o: any, cc: JSConversionContext) {
    if (o.constructor === TestNode) {
        if (o.value === "v3") {
            return "tn3";
        } else if (o.value === "v2") {
            let r = cc.getDefaultConversion();
            r.isV2 = true;
            return r;
        } else {
            return cc.getDefaultConversion();
        }
    }
}

assert.deepEqual(convert2JS(tn1, c), {
    value: "v1",
    node: {
        value: "v2",
        isV2: true,
        node: "tn3",
        node2: "tn3"
    }
}, "convert2JS");
```