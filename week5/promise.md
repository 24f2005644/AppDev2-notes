# JavaScript Promises: Detailed Notes

## 1. What is a Promise?
A **Promise** is an object representing the eventual completion (or failure) of an asynchronous operation and its resulting value. It acts as a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers with an asynchronous action's eventual success value or failure reason.

Instead of immediately returning the final value, the asynchronous method returns a *promise* to supply the value at some point in the future.

### States of a Promise
A Promise is always in one of these three mutually exclusive states:
- **`pending`**: Initial state, neither fulfilled nor rejected. The operation has not completed yet.
- **`fulfilled`**: Meaning that the operation was completed successfully.
- **`rejected`**: Meaning that the operation failed.

*Note: A promise is said to be **settled** if it is either fulfilled or rejected, but not pending.*

---

## 2. Creating a Promise

A Promise is created using the `new Promise` constructor. It takes a callback function (known as the *executor*) which takes two arguments: `resolve` and `reject`.

- `resolve(value)`: Call this function when the async task completes successfully to change the state to **fulfilled** and pass the `value`.
- `reject(error)`: Call this function when the async task fails to change the state to **rejected** and pass an `error` reason.

**Example:**
```javascript
const myPromise = new Promise((resolve, reject) => {
  let success = true; // Simulating a condition
  
  setTimeout(() => {
    if (success) {
      resolve("Operation was successful!");
    } else {
      reject("Operation failed!");
    }
  }, 1000);
});
```

---

## 3. Promise Instance Methods (Consuming Promises)

Once a Promise is created, you can consume it (handle its results or errors) using instance methods: `.then()`, `.catch()`, and `.finally()`.

### `.then(onFulfilled, onRejected)`
Appends fulfillment and rejection handlers to the promise, and returns a new promise resolving to the return value of the called handler.
Usually, we only pass the `onFulfilled` handler to `.then()` and use `.catch()` for errors.

**Example:**
```javascript
myPromise.then((result) => {
  console.log('Success:', result); // Output: Success: Operation was successful!
});
```

### `.catch(onRejected)`
Appends a rejection handler callback to the promise, and returns a new promise resolving to the return value of the callback if it is called, or to its original fulfillment value if the promise is instead fulfilled.

**Example:**
```javascript
myPromise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error('Error:', error);
  });
```

### `.finally(onFinally)`
Appends a handler to the promise, and returns a new promise that is resolved when the original promise is resolved or rejected. The handler is called when the promise is settled, whether fulfilled or rejected. Great for cleanup operations (e.g., hiding a loading spinner).

**Example:**
```javascript
let isLoading = true;

myPromise
  .then((result) => console.log(result))
  .catch((error) => console.error(error))
  .finally(() => {
    isLoading = false;
    console.log('Operation completed (success or failure).');
  });
```

---

## 4. Promise Static Methods (Combinators & Utilities)

The `Promise` object has several static methods used to handle multiple promises simultaneously or easily create settled promises.

### 1. `Promise.all(iterable)`
Takes an iterable of promises. 
- **Fulfills** when **ALL** of the promises fulfill. The returned promise resolves to an array containing all the resolved values in the same order as the input.
- **Rejects** immediately if **ANY** of the promises reject, returning the reason of the first rejected promise.

**Example:**
```javascript
const p1 = Promise.resolve(10);
const p2 = Promise.resolve(20);
const p3 = Promise.resolve(30);

Promise.all([p1, p2, p3]).then(values => {
  console.log(values); // [10, 20, 30]
});
```

### 2. `Promise.allSettled(iterable)`
Takes an iterable of promises.
- **Fulfills** when **ALL** promises settle (either fulfill or reject). 
- Returns an array of objects that describe the outcome of each promise (`{status: "fulfilled", value: ...}` or `{status: "rejected", reason: ...}`).
- *Unlike `Promise.all()`, it will never reject due to a failing promise.*

**Example:**
```javascript
const pA = Promise.resolve("Success");
const pB = Promise.reject("Failed");

Promise.allSettled([pA, pB]).then(results => {
  console.log(results);
  /* Output:
  [
    { status: 'fulfilled', value: 'Success' },
    { status: 'rejected', reason: 'Failed' }
  ]
  */
});
```

### 3. `Promise.race(iterable)`
Takes an iterable of promises.
- **Settles** as soon as the **FIRST** promise settles (whether it fulfills or rejects).
- Useful for timeouts.

**Example:**
```javascript
const slowPromise = new Promise(resolve => setTimeout(() => resolve("Slow"), 500));
const fastPromise = new Promise(resolve => setTimeout(() => resolve("Fast"), 100));

Promise.race([slowPromise, fastPromise]).then(value => {
  console.log(value); // "Fast"
});
```

### 4. `Promise.any(iterable)`
Takes an iterable of promises.
- **Fulfills** as soon as the **FIRST** promise **fulfills**.
- **Rejects** only if **ALL** promises reject, returning an `AggregateError`.
- Think of it as the opposite of `Promise.all()`.

**Example:**
```javascript
const pFail = Promise.reject("Error");
const pSuccess = new Promise(resolve => setTimeout(() => resolve("Success"), 200));

Promise.any([pFail, pSuccess])
  .then(value => console.log(value)) // "Success"
  .catch(error => console.log(error)); 
```

### 5. `Promise.resolve(value)`
Returns a new Promise object that is already resolved with the given value.

**Example:**
```javascript
const p = Promise.resolve("Instant success!");
p.then(res => console.log(res));
```

### 6. `Promise.reject(reason)`
Returns a new Promise object that is already rejected with the given reason.

**Example:**
```javascript
const pError = Promise.reject(new Error("Instant failure!"));
pError.catch(err => console.error(err.message));
```

---

## 5. Chaining Promises
Because `.then()` and `.catch()` return a *new* promise, they can be chained together. This is a powerful feature for executing sequential asynchronous tasks.

**Example:**
```javascript
fetch('https://jsonplaceholder.typicode.com/users/1')
  .then(response => response.json()) // returns a promise
  .then(user => {
    console.log(user.name);
    return fetch(`https://jsonplaceholder.typicode.com/posts?userId=${user.id}`); // returns another promise
  })
  .then(response => response.json())
  .then(posts => {
    console.log(`User has ${posts.length} posts.`);
  })
  .catch(error => {
    console.error('Something went wrong:', error);
  });
```

---

## 6. Async/Await: Deep Dive
`async` and `await` are an extension of Promises, introduced in ES2017 (ES8), that provide syntactic sugar for working with asynchronous operations. They allow you to write asynchronous code that looks and behaves almost identically to synchronous code, making it far easier to read, write, and maintain.

### The `async` Keyword
Placing the `async` keyword in front of a function declaration turns it into an asynchronous function.

**Key Behaviors of `async` functions:**
1. **Always returns a Promise:** Even if you return a primitive value (like a string or a number), the `async` function automatically wraps it in a resolved Promise.
2. **Implicit Resolution:** If the function returns `return 42;`, it is equivalent to returning `Promise.resolve(42)`.
3. **Implicit Rejection:** If an error is thrown inside the `async` function, the returned Promise is automatically rejected with that error.

**Example:**
```javascript
async function greet() {
  return "Hello World!"; // Implicitly wrapped in Promise.resolve()
}

greet().then(message => console.log(message)); // "Hello World!"
```

### The `await` Keyword
The `await` keyword can **only** be used inside an `async` function (with the exception of Top-Level Await in ES modules). 

**Key Behaviors of `await`:**
1. **Pauses Execution:** It pauses the execution of the *surrounding `async` function* until the Promise settles (resolves or rejects). 
2. **Unwraps the Value:** Once the Promise resolves, `await` extracts and returns the resolved value.
3. **Non-blocking:** While the `async` function is paused waiting for the Promise, the JavaScript engine can still perform other tasks (like handling user events or running other scripts). It does not block the main thread.

### Error Handling: `try...catch`
Because `async/await` makes code look synchronous, we can use the standard synchronous `try...catch` blocks to handle Promise rejections, completely replacing `.catch()`.

**Example: Sequential Execution & Error Handling**
```javascript
function getUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id === 1) resolve({ id: 1, name: "Alice" });
      else reject(new Error("User not found"));
    }, 1000);
  });
}

async function displayUser(id) {
  try {
    console.log(`Fetching user ${id}...`);
    
    // Execution pauses here until the Promise resolves or rejects
    const user = await getUser(id); 
    console.log("Success! User:", user.name);
    
  } catch (error) {
    // If the promise rejects, execution immediately jumps here
    console.error("Failed:", error.message);
  } finally {
    console.log("Operation complete.");
  }
}

displayUser(1); // Will succeed
displayUser(2); // Will fail and hit the catch block
```

### Parallel Execution with `Promise.all` & `await`
A common mistake with `await` is accidentally running independent tasks sequentially, which slows down the application. If you have multiple Promises that do not depend on each other, you should run them in parallel using `Promise.all()`.

**Anti-pattern (Sequential - Slow):**
```javascript
async function getDashboardData() {
  // Takes 1s
  const users = await fetchUsers(); 
  // Waits for users to finish, then takes 1s (Total: 2s)
  const posts = await fetchPosts(); 
}
```

**Best Practice (Parallel - Fast):**
```javascript
async function getDashboardData() {
  // Both requests start at the same time
  const usersPromise = fetchUsers();
  const postsPromise = fetchPosts();
  
  // We await both to finish together (Total: ~1s)
  const [users, posts] = await Promise.all([usersPromise, postsPromise]);
  
  console.log("Dashboard data loaded:", users, posts);
}
```

### Top-Level Await (ES2022)
In modern JavaScript (specifically inside ES Modules with `type="module"`), you can use the `await` keyword at the top level of your file, outside of an `async` function. This is extremely useful for module initialization, like waiting for a database connection before exporting the module.

**Example (Inside a module):**
```javascript
// db.js
const connection = await connectToDatabase();
export { connection };
```

---

## 7. The Fetch API (Making API Calls)
The `fetch()` API is a modern, built-in JavaScript function for making network requests to APIs (like getting or sending data to a server). It relies heavily on Promises, meaning you can handle the results using `.then().catch()` or `async/await`.

### Key Concepts
1. **Making the Request**: `fetch(url)` returns a Promise that resolves to a `Response` object.
2. **Extracting Data**: The `Response` object doesn't contain the raw JSON immediately. You must call a method like `.json()` on it, which *also* returns a Promise.
3. **Error Handling**: `fetch()` only rejects its Promise on a **network error** (like being offline). It does *not* reject on HTTP errors (like `404 Not Found`). You must manually check the `response.ok` property.

---

### Example 1: Basic GET Request (using `.then`)
This is the traditional way to use `fetch` without `async/await`.

```javascript
fetch('https://jsonplaceholder.typicode.com/users/1')
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    return response.json(); // Returns a second promise
  })
  .then(user => console.log("User:", user.name))
  .catch(error => console.error("Fetch failed:", error.message));
```

### Example 2: Basic GET Request (using `async/await`)
This does the exact same thing as Example 1, but reads more like synchronous code.

```javascript
async function getUser() {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users/1');
    
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    
    const user = await response.json();
    console.log("User:", user.name);
  } catch (error) {
    console.error("Fetch failed:", error.message);
  }
}
```

### Example 3: POST Request (Sending Data)
To send data (like creating a new user), you need to pass a configuration object as the second argument to `fetch`. This works exactly the same whether you use `.then` or `async/await`. 

Here is the `async/await` approach:

```javascript
async function createPost(newPostData) {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
      method: 'POST', // HTTP Method
      headers: { 'Content-Type': 'application/json' }, // Tell server it's JSON
      body: JSON.stringify(newPostData) // Convert JS object to JSON string
    });
    
    if (!response.ok) throw new Error(`HTTP error! Status: ${response.status}`);
    
    const savedPost = await response.json();
    console.log("Created post:", savedPost);
  } catch (error) {
    console.error("Error creating post:", error.message);
  }
}

createPost({ title: 'My New Post', body: 'Content' });
```

---

## 8. Axios (Optional/Extra)
[Axios](https://axios-http.com/) is a very popular, Promise-based, third-party HTTP client for the browser and Node.js. While `fetch()` is built into the browser, many developers prefer Axios because it simplifies several common tasks (like handling JSON and HTTP errors) and provides a cleaner API out of the box.

### Implementation / Installation
Because Axios is a third-party library, you must include it in your project before using it.
- **Via CDN (in an HTML file):**
  ```html
  <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
  ```
- **Via NPM (in a Node/React/Vue project):**
  ```bash
  npm install axios
  ```

### Example 1: Basic GET Request (using `.then`)
Notice how we don't need to manually check for HTTP errors or parse JSON.

```javascript
axios.get('https://jsonplaceholder.typicode.com/users/1')
  .then(response => {
    // The data is automatically parsed and placed in response.data
    console.log("User Data:", response.data); 
  })
  .catch(error => {
    // Axios automatically rejects on HTTP errors (like 404/500)!
    console.error("Axios request failed:", error.message);
  });
```

### Example 2: POST Request (using `async/await`)
Sending data with Axios is significantly cleaner than with `fetch()`. You don't need to manually stringify the body or set the `Content-Type` headers; Axios does this automatically.

```javascript
async function createPost(newPostData) {
  try {
    // The second argument is the data payload
    const response = await axios.post('https://jsonplaceholder.typicode.com/posts', newPostData);
    
    console.log("Created post:", response.data);
  } catch (error) {
    // error.response contains the error details sent by the server
    if (error.response) {
      console.error(`Server Error: ${error.response.status}`);
    } else {
      console.error("Network Error:", error.message);
    }
  }
}

createPost({ title: 'Axios is great', body: 'Much less boilerplate.' });
```

### Advanced Features of Axios
1. **Interceptors:** You can intercept requests or responses before they are handled by `then` or `catch`. This is extremely useful for automatically attaching Authorization tokens to every request.
2. **Global Defaults:** You can set global defaults (like a Base URL or default headers) so you don't have to repeat them in every call (`axios.defaults.baseURL = 'https://api.example.com';`).
3. **Timeout:** You can easily set a timeout in the configuration (`axios.get('/user', { timeout: 5000 })`).

### Fetch vs Axios Comparison

| Feature | `fetch()` | `axios` |
| :--- | :--- | :--- |
| **Origin** | Built into modern browsers. No installation needed. | Third-party library. Needs to be installed (NPM or CDN). |
| **JSON Parsing** | Manual. You must call `.json()` on the response. | **Automatic.** The parsed JSON is available at `response.data`. |
| **HTTP Errors (404, 500)**| Does **not** reject. You must check `response.ok`. | **Automatically rejects.** Errors are caught in `.catch()` or `try...catch`. |
| **Data Sending (POST)** | Needs `JSON.stringify(body)` and manual `Content-Type` headers. | Automatically stringifies objects and sets standard JSON headers. |
| **Timeouts** | Requires complex `AbortController` setup. | Built-in using the `timeout` property in the config. |
| **Interceptors** | Needs custom wrapper functions. | Built-in support (`axios.interceptors.request.use(...)`). |

**Summary:** 
Use **`fetch()`** when you want to minimize dependencies and are building something simple, as it comes built into the browser. 
Use **`axios`** in larger applications where you need advanced features (like interceptors and timeouts), or you simply want to write less boilerplate code for parsing JSON, sending data, and handling HTTP errors.
