# Vue.js Routing: A Beginner's Guide

Welcome to the guide on Vue.js Routing! This guide will help you understand how to navigate between different pages (components) in a Single Page Application (SPA) using **Vue Router**, the official routing library for Vue.js.

## What is Vue Router?

In a traditional website, clicking a link causes the browser to request a whole new HTML page from the server. In a Single Page Application (SPA), the browser only loads one web page. When the user navigates, JavaScript dynamically updates the current page with new content rather than loading entire new pages from the server.

**Vue Router** is the library that maps your URLs to Vue components. When the URL changes, Vue Router automatically renders the correct component for that specific URL.

---

## 1. Getting Started: Basic Setup

To use Vue Router, you need to map routes (URLs) to components.

### HTML Structure
In your HTML, you use two special components provided by Vue Router:
1. `<router-link>`: The component used for navigation (it renders as an `<a>` tag).
2. `<router-view>`: The placeholder where the matched component will be displayed.

```html
<div id="app">
  <h1>My First Vue Router App</h1>
  
  <!-- Navigation links -->
  <nav>
    <!-- Use router-link component for navigation. -->
    <!-- Specify the link by passing the `to` prop. -->
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link>
  </nav>
  
  <!-- Route outlet -->
  <!-- The component matched by the current route will render here -->
  <router-view></router-view>
</div>
```

### JavaScript Setup
Here is how you set up the router in your Vue instance.

```javascript
// 1. Define route components.
// These are standard Vue components.
const Home = { template: '<div>Welcome to the Home Page!</div>' }
const About = { template: '<div>This is the About Page.</div>' }

// 2. Define your routes
// Each route is an object that maps a URL `path` to a `component`.
const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About }
]

// 3. Create the router instance and pass the `routes` array
const router = new VueRouter({
  routes // short for `routes: routes`
})

// 4. Create and mount the root instance.
// Make sure to inject the router into the Vue instance to make the whole app router-aware.
const app = new Vue({
  router
}).$mount('#app')
```

---

## 2. Dynamic Route Matching

Sometimes you need to map routes to the same component based on a pattern, like user IDs. For example, a `User` component should render for `/user/1` and `/user/2`, but display different user data.

We achieve this using **Dynamic Segments** (parameters) denoted by a colon `:`.

### JavaScript
```javascript
const User = { 
  // The route parameter is accessible inside the component via $route.params
  template: '<div>User Profile for ID: {{ $route.params.id }}</div>' 
}

const router = new VueRouter({
  routes: [
    // The dynamic segment starts with a colon ":"
    { path: '/user/:id', component: User }
  ]
})
```

### HTML
```html
<div id="app">
  <router-link to="/user/123">Go to User 123</router-link>
  <router-link to="/user/456">Go to User 456</router-link>
  
  <router-view></router-view>
</div>
```
When you click "Go to User 123", the URL becomes `/user/123`, and the template will dynamically render "User Profile for ID: 123".

---

## 3. Programmatic Navigation

Besides using `<router-link>` to navigate in your HTML, you can also navigate programmatically using JavaScript. This is highly useful when you want to redirect a user after an action (like a successful login).

Inside any Vue instance or component, you have access to the router instance as `this.$router`. You can use the `this.$router.push()` method to navigate.

### JavaScript
```javascript
const Login = {
  template: `
    <div>
      <h2>Login Page</h2>
      <button @click="loginUser">Log In</button>
    </div>
  `,
  methods: {
    loginUser() {
      // 1. Simulate a login action
      alert('Logged in successfully!');
      
      // 2. Navigate to the dashboard page programmatically
      this.$router.push('/dashboard');
    }
  }
}

const Dashboard = { template: '<div>Welcome to your Dashboard!</div>' }

const router = new VueRouter({
  routes: [
    { path: '/login', component: Login },
    { path: '/dashboard', component: Dashboard }
  ]
})
```

---

## 4. Named Routes

Sometimes it is more convenient to identify a route with a specific name, especially when linking to a route or navigating programmatically. This prevents you from hardcoding URLs throughout your app.

### JavaScript Setup
```javascript
const router = new VueRouter({
  routes: [
    {
      path: '/user/:userId',
      name: 'user-profile', // Give the route a name
      component: User
    }
  ]
})
```

### Linking to a Named Route (HTML)
To link to a named route, you pass an object to the `router-link`'s `to` prop. You must use `v-bind` (or the `:` shorthand) to pass an object rather than a standard string.

```html
<!-- Use :to to pass an object with the route name and any required params -->
<router-link :to="{ name: 'user-profile', params: { userId: 123 }}">
  View User 123 Profile
</router-link>
```

### Programmatic Navigation (JavaScript)
```javascript
// Navigate using the route name and passing params
this.$router.push({ name: 'user-profile', params: { userId: 123 }})
```
This approach is much cleaner, especially when URLs get long. If you decide to change the URL path in your router setup later (e.g., from `/user/:id` to `/members/:id`), you won't have to update all your HTML links or JavaScript push methods!

---

## Quick Summary

- **`<router-link>`**: Use this component in HTML to create clickable navigation links.
- **`<router-view>`**: The outlet component where the matched route's component will visually render.
- **`this.$router.push()`**: Use this method in your JavaScript code to trigger navigation programmatically.
- **`this.$route.params`**: Use this to access dynamic segments (parameters) from the current URL inside your components.
