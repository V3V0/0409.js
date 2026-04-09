#### 각 코드의 `console.log` 출력 순서 예측

- - -

**Q1.**
```javascript
console.log("1. Start");

setTimeout(() => {
  console.log("2. Timeout");
}, 0);

console.log("3. End");
```

- - -

**Q2.**
```javascript
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

Promise.resolve().then(() => {
  console.log("C");
});

console.log("D");
```

- - -

**Q3.**

```javascript
console.log("Start");

new Promise((resolve) => {
  console.log("Inside Promise"); 
  resolve();
}).then(() => {
  console.log("Then 1");
});

console.log("End");
```

- - -

**Q4.**

```javascript
async function asyncFunc() {
  console.log("Async Start");
  await console.log("Await Inner"); 
  console.log("Async End");        
}

console.log("Global Start");
asyncFunc();
console.log("Global End");
```

- - -

**Q5.**
```javascript
console.log("1");

setTimeout(() => {
  console.log("2");
}, 0);

async function test() {
  console.log("3");
  await Promise.resolve();
  console.log("4");
}

test();

new Promise((resolve) => {
  console.log("5");
  resolve();
}).then(() => {
  console.log("6");
});

console.log("7");
```
- - - 
