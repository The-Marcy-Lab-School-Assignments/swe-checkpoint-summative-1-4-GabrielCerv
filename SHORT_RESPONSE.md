# Short Response Questions

Answer each question completely but concisely. Use proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or MDN, but do NOT copy and paste definitions verbatim — write answers in your own words.

You can earn up to **6 points per question** (3 points for technical content, 3 points for writing quality).

Before submitting, use a spell checker to ensure your responses are free of grammar and spelling errors.

---

### Question 1: Scope

The following code throws a `ReferenceError` at runtime. Explain **why** this error occurs. Your answer must use the word **scope**.

```js
const calculateFinalPrice = (price, hasCoupon) => {
  const taxMultiplier = 1.1;
  if (hasCoupon) {
    let finalPrice = (price - 5) * taxMultiplier;  
  } else {
    let finalPrice = price * taxMultiplier;
  }
  return finalPrice;
}

calculateFinalPrice(50, true);
```

**Your Answer:**

The reason this throws a Reference Error is because the variable finalPrice being a `let` variable which is block-scoped so finalPrice ends up being something that doesn't truly exist in the end after its called back because it is destroyed once the block finishes executing. The final return statement is also outside of both blocks, and the **scope** of the function only attempting to accessa variable that was not declared there. 


### Question 2: Encapsulation and Private Fields

Explain what **encapsulation** means in object-oriented programming. What does the `#` syntax do in a JavaScript class, and why is it useful?

**Your Answer:**

**encapsulation** in object-oriented programming is the idea of maintaining an object's data bundled together, with strict methods that can operate only on it, which also maintaining safety from outside code/coders.

The `#` syntax in Javascript marks a field as private. a field ike #recipes can only be read or written from inside the class body. This all helps to prevent outside code from directly mutating internal state in any incorrect ways. it also returns a copy of the array not the actual array.


### Question 3: Flexbox vs. CSS Grid

Explain the difference between **Flexbox** and **CSS Grid** and provide an example of a component of a website that would use each.

**Your Answer:**

The difference between **Flexbox** and **CSS Grid** is that **Flexbox** is one-dimensional because it arranges the items in a single row or column, while **CSS Grid** is two-dimensional which lets you define rows and columns together to ine up more precise in directions to allow for a photo gallery.
--- 

### Question 4: Async Execution Order

In what order will the numbers be logged when this code runs? List them and explain why they appear in that order.

```js
console.log('1');

const loadRecipe = async (id) => {
  console.log('2');
  const response = await fetch(`https://dummyjson.com/recipes/${id}`);
  const data = await response.json();
  console.log('3');
  return data;
};

loadRecipe(1);
console.log('4');
```

**Your Answer:**

The order 1,2,3,4. Synchronous code runs first first so it logs 1 immediately.loadRecipe(1) starts executing and runs synchronously up until its first await, so 2 logs right away too. At await fetch(...), the function pauses and hands control back instead of blocking, so 4 logs next. Only after the fetch resolves does loadRecipe resume and log 3 last.
---
