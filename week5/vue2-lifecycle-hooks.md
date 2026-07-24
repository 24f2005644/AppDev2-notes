# Vue 2 Lifecycle Hooks

Every Vue instance goes through a series of initialization steps when it's created - for example, it needs to set up data observation, compile the template, mount the instance to the DOM, and update the DOM when data changes. Along the way, it also runs functions called **lifecycle hooks**, giving users the opportunity to add their own code at specific stages.

## Lifecycle Hooks Summary

| Hook | Data (`this.$data`) Available? | DOM (`this.$el`) Available? |
| :--- | :---: | :---: |
| `beforeCreate` | ❌ No | ❌ No |
| `created` | ✅ Yes | ❌ No |
| `beforeMount` | ✅ Yes | ❌ No |
| `mounted` | ✅ Yes | ✅ Yes |
| `beforeUpdate` | ✅ Yes | ✅ Yes |
| `updated` | ✅ Yes | ✅ Yes |
| `beforeDestroy`| ✅ Yes | ✅ Yes |
| `destroyed` | ✅ Yes | ❌ No |

---

## 1. Creation Phase (Initialization)
These hooks run when the component is being initialized. They are the only hooks that run during server-side rendering (SSR).

### `beforeCreate`
- **When it's called:** Synchronously, immediately after the instance is initialized.
- **State:** Data observation (`data`), computed properties, methods, and watch/event setup have **not** been processed yet.
- **Use case:** Setting up non-reactive properties, or adding plugins/mixins that need to be applied before data observation.

**Example:**
```javascript
export default {
  beforeCreate() {
    console.log('beforeCreate: Data is not yet reactive.');
    console.log('Data:', this.message); // undefined
  },
  data() {
    return {
      message: 'Hello Vue!'
    };
  }
}
```

### `created`
- **When it's called:** Synchronously, after the instance is created.
- **State:** The instance has finished processing the options. Data observation, computed properties, methods, and watch/event callbacks have been set up. However, the mounting phase has not been started, and the `$el` property (the DOM element) is **not** available yet.
- **Use case:** This is the most common place to fetch data from an API (e.g., AJAX calls), initialize state, or set up event listeners.

**Example:**
```javascript
export default {
  data() {
    return {
      users: []
    };
  },
  created() {
    console.log('created: Data is reactive, but DOM is not ready.');
    // Good place for API calls
    fetch('https://api.example.com/users')
      .then(res => res.json())
      .then(data => {
        this.users = data;
      });
  }
}
```

---

## 2. Mounting Phase (DOM Insertion)
These hooks run right before and after the component is inserted into the DOM.

### `beforeMount`
- **When it's called:** Right before the mounting begins. The `render` function is about to be called for the first time, and the template has been compiled.
- **State:** The `$el` property is not yet bound to the DOM.
- **Use case:** Rarely used. Can be used if you need to do something immediately before the initial render.

**Example:**
```javascript
export default {
  beforeMount() {
    console.log('beforeMount: Template compiled, about to render.');
    console.log('DOM Element:', this.$el); // undefined
  }
}
```

### `mounted`
- **When it's called:** After the instance has been mounted to the DOM. `el` is replaced by the newly created `vm.$el`.
- **State:** The component is fully rendered and in the DOM. You can now access and manipulate the DOM directly.
- **Caveat:** `mounted` does **not** guarantee that all child components have also been mounted. To wait until the entire view (including children) is rendered, use `vm.$nextTick` inside `mounted`.
- **Use case:** Manipulating the DOM, integrating third-party DOM libraries (like Chart.js or jQuery plugins), or sometimes fetching data if it requires the DOM to be ready.

**Example:**
```javascript
export default {
  mounted() {
    console.log('mounted: Component is in the DOM.');
    console.log('DOM Element:', this.$el); // <div id="app">...</div>
    
    // Accessing a child element using ref (assuming <input ref="myInput"> in template)
    this.$refs.myInput.focus();
    
    this.$nextTick(function () {
      // Code that will run only after the entire view has been rendered
      console.log('All children are mounted.');
    });
  }
}
```

---

## 3. Updating Phase (Re-rendering)
These hooks run whenever reactive data used in the template changes, causing the component to re-render.

### `beforeUpdate`
- **When it's called:** When data changes, right **before** the DOM is patched and re-rendered.
- **State:** The component's state has changed, but the DOM reflects the old state.
- **Use case:** Reading the existing DOM state before an update (e.g., to manually remove added event listeners before they get overwritten, or recording the scroll position).

**Example:**
```javascript
export default {
  data() {
    return {
      counter: 0
    };
  },
  beforeUpdate() {
    console.log('beforeUpdate: Data changed, DOM is about to update.');
    // Example: Getting scroll position before DOM update
    this.previousScroll = this.$el.scrollTop;
  }
}
```

### `updated`
- **When it's called:** After a data change causes the virtual DOM to be re-rendered and patched.
- **State:** The component's DOM has been updated to reflect the new state.
- **Caveat:** Avoid changing reactive state inside this hook! Doing so can trigger an infinite update loop. Use computed properties or watchers instead if you need to react to state changes. Like `mounted`, use `vm.$nextTick` to wait for all children to update.
- **Use case:** Interacting with the DOM after it has updated based on state changes.

**Example:**
```javascript
export default {
  updated() {
    console.log('updated: DOM has been re-rendered.');
    this.$nextTick(function () {
      // Code that will run only after the entire view has been updated
      console.log('All children are updated.');
    });
  }
}
```

---

## 4. Destruction Phase (Teardown)
These hooks run when the component is being removed or destroyed.

### `beforeDestroy`
- **When it's called:** Right before a Vue instance is destroyed.
- **State:** The instance is still fully functional (data, methods, DOM are all still accessible).
- **Use case:** Performing necessary cleanups to prevent memory leaks. This includes destroying third-party libraries, invalidating timers/intervals (`clearInterval`), or removing custom event listeners (`$off`).

**Example:**
```javascript
export default {
  data() {
    return {
      timer: null
    };
  },
  created() {
    this.timer = setInterval(() => {
      console.log('Timer running...');
    }, 1000);
  },
  beforeDestroy() {
    console.log('beforeDestroy: Cleaning up resources.');
    // Clear the interval to prevent memory leaks
    clearInterval(this.timer);
  }
}
```

### `destroyed`
- **When it's called:** After the Vue instance has been destroyed.
- **State:** All directives have been unbound, all event listeners have been removed, and all child Vue instances have been destroyed.
- **Use case:** Final cleanup, informing other parts of the application that the component is gone.

**Example:**
```javascript
export default {
  destroyed() {
    console.log('destroyed: Component is completely torn down.');
  }
}
```

---

## Visual Summary Diagram (Flow)
1. **new Vue()** -> `beforeCreate` -> Init Data & Events -> `created`
2. Compile Template -> `beforeMount` -> Mount to DOM -> `mounted`
3. Data Changes -> `beforeUpdate` -> Patch DOM -> `updated`
4. Component Destroyed -> `beforeDestroy` -> Teardown -> `destroyed`
