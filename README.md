# Vue 3 Project - Complete Guide

## 🎯 What is Vue.js?

Vue.js is a progressive JavaScript framework for building user interfaces. It's similar to React but with some key differences in philosophy and approach.

## 🔄 Vue vs React: Key Differences

Since you know React, here's a quick comparison to help you understand Vue:

### 1. **Template Syntax**
- **React**: Uses JSX (JavaScript XML) - everything is JavaScript
  ```jsx
  function Component() {
    return <div>Hello {name}</div>
  }
  ```

- **Vue**: Uses HTML-like templates with special directives
  ```vue
  <template>
    <div>Hello {{ name }}</div>
  </template>
  ```

### 2. **Component Structure**
- **React**: Single function/class that returns JSX
  ```jsx
  function MyComponent() {
    const [count, setCount] = useState(0)
    return <button onClick={() => setCount(count + 1)}>{count}</button>
  }
  ```

- **Vue**: Single File Components (SFC) with `<script>`, `<template>`, and `<style>` sections
  ```vue
  <script setup>
  import { ref } from 'vue'
  const count = ref(0)
  </script>
  
  <template>
    <button @click="count++">{{ count }}</button>
  </template>
  ```

### 3. **State Management**
- **React**: `useState`, `useReducer`, or external libraries (Redux, Zustand)
- **Vue**: `ref()`, `reactive()`, or Pinia (similar to Redux/Zustand)

### 4. **Reactivity System**
- **React**: Manual dependency tracking with hooks
- **Vue**: Automatic reactivity - Vue tracks dependencies automatically

### 5. **Styling**
- **React**: CSS-in-JS, CSS modules, or separate CSS files
- **Vue**: Scoped styles built-in with `<style scoped>`

## 🏗️ How Vue Works

### Core Concepts

1. **Reactivity**: Vue automatically tracks dependencies and updates the DOM when data changes
2. **Components**: Reusable pieces of UI (like React components)
3. **Directives**: Special attributes that start with `v-` (like `v-if`, `v-for`, `v-model`)
4. **Composition API**: Vue 3's modern way of writing components (similar to React Hooks)

### Vue 3 Composition API (Similar to React Hooks)

```vue
<script setup>
import { ref, computed, onMounted } from 'vue'

// Similar to useState
const count = ref(0)

// Similar to useMemo
const doubleCount = computed(() => count.value * 2)

// Similar to useEffect
onMounted(() => {
  console.log('Component mounted')
})

function increment() {
  count.value++ // Note: .value is needed for refs
}
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <p>Double: {{ doubleCount }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>
```

### Common Directives

- `v-if` / `v-else` - Conditional rendering (like React's `&&` or ternary)
- `v-for` - Looping (like React's `.map()`)
- `v-model` - Two-way data binding (like controlled inputs in React)
- `v-bind` or `:` - Bind attributes (like React's `{...props}`)
- `v-on` or `@` - Event listeners (like React's `onClick`)
- `v-show` - Toggle visibility (CSS display, not DOM removal)

## 📁 Project Folder Structure

```
vue-project/
│
├── public/                 # Static assets (like React's public folder)
│   └── favicon.ico
│
├── src/                    # Source code (like React's src folder)
│   ├── assets/            # Images, CSS files (like React's assets)
│   │   ├── logo.svg
│   │   ├── main.css       # Global styles
│   │   └── base.css       # Base styles
│   │
│   ├── components/        # Reusable Vue components (like React components)
│   │   ├── HelloWorld.vue # Example component
│   │   ├── icons/         # Icon components
│   │   └── __tests__/     # Component tests
│   │
│   ├── views/             # Page-level components (like React pages/routes)
│   │   ├── HomeView.vue   # Home page
│   │   └── AboutView.vue  # About page
│   │
│   ├── router/            # Vue Router configuration (like React Router)
│   │   └── index.ts       # Route definitions
│   │
│   ├── stores/            # Pinia stores (like Redux stores or Zustand)
│   │   └── counter.ts     # Example store
│   │
│   ├── App.vue            # Root component (like React's App.jsx)
│   └── main.ts            # Entry point (like React's index.jsx)
│
├── e2e/                   # End-to-end tests (Playwright)
│
├── index.html             # HTML entry point (like React's index.html)
├── vite.config.ts         # Vite configuration (like webpack.config.js)
├── package.json           # Dependencies and scripts
└── tsconfig.json          # TypeScript configuration
```

## 🔑 Key Files Explained

### `src/main.ts`
- **Purpose**: Entry point of the application (like React's `index.jsx`)
- **What it does**: 
  - Creates the Vue app instance
  - Registers plugins (Router, Pinia)
  - Mounts the app to the DOM

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { createPinia } from 'pinia'

const app = createApp(App)
app.use(createPinia())  // State management
app.use(router)         // Routing
app.mount('#app')       // Mount to DOM
```

### `src/App.vue`
- **Purpose**: Root component (like React's `App.jsx`)
- **Structure**: Contains `<script>`, `<template>`, and `<style>` sections
- **What it does**: Sets up the main layout and router view

### `src/components/HelloWorld.vue`
- **Purpose**: Example component showing Vue component structure
- **Key features**:
  - `defineProps()` - Define component props (like React props)
  - Template with `{{ }}` for interpolation
  - Scoped styles

### `src/router/index.ts`
- **Purpose**: Route configuration (like React Router)
- **What it does**: Defines all application routes and their components

### `src/stores/counter.ts`
- **Purpose**: Pinia store (like Redux store or Zustand)
- **What it does**: Manages global state using Composition API

### `vite.config.ts`
- **Purpose**: Vite build tool configuration
- **What it does**: Configures plugins, aliases, and build settings
- **Note**: Vite is faster than Webpack (used in Create React App)

## 🚀 Available Scripts

```bash
npm run dev          # Start development server (like npm start in React)
npm run build        # Build for production (like npm run build in React)
npm run preview      # Preview production build
npm run test:unit    # Run unit tests (Vitest)
npm run test:e2e     # Run end-to-end tests (Playwright)
npm run lint         # Lint code
npm run format       # Format code with Prettier
```

## 📚 Vue Concepts You Need to Know

### 1. **Single File Components (SFC)**
Vue components are `.vue` files with three sections:
- `<script setup>` - Component logic
- `<template>` - HTML template
- `<style scoped>` - Component styles

### 2. **Reactivity with `ref()` and `reactive()`**
```vue
<script setup>
import { ref, reactive } from 'vue'

// For primitives (string, number, boolean)
const count = ref(0)
console.log(count.value) // Access with .value

// For objects/arrays
const state = reactive({ name: 'Vue', version: 3 })
console.log(state.name) // Direct access, no .value
</script>
```

### 3. **Props and Emits**
```vue
<script setup>
// Define props (like React props)
const props = defineProps<{
  title: string
  count?: number
}>()

// Emit events (like React callbacks)
const emit = defineEmits<{
  update: [value: number]
}>()

function handleClick() {
  emit('update', 10)
}
</script>
```

### 4. **Computed Properties**
```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)
// Similar to useMemo in React
const doubleCount = computed(() => count.value * 2)
</script>
```

### 5. **Lifecycle Hooks**
```vue
<script setup>
import { onMounted, onUnmounted } from 'vue'

// Similar to useEffect(() => {}, [])
onMounted(() => {
  console.log('Component mounted')
})

onUnmounted(() => {
  console.log('Component unmounted')
})
</script>
```

### 6. **Watchers**
```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

// Similar to useEffect(() => {}, [count])
watch(count, (newValue, oldValue) => {
  console.log(`Count changed from ${oldValue} to ${newValue}`)
})
</script>
```

## 🎨 Template Syntax Examples

### Conditional Rendering
```vue
<template>
  <!-- Like React: {condition && <div>...</div>} -->
  <div v-if="isVisible">Visible</div>
  <div v-else>Hidden</div>
</template>
```

### Lists
```vue
<template>
  <!-- Like React: {items.map(item => <div key={item.id}>{item.name}</div>)} -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

### Event Handling
```vue
<template>
  <!-- Like React: <button onClick={handleClick}> -->
  <button @click="handleClick">Click me</button>
  
  <!-- With parameters -->
  <button @click="handleClick(id)">Click</button>
</template>
```

### Two-way Binding
```vue
<template>
  <!-- Like React controlled input but simpler -->
  <input v-model="message" />
  <p>{{ message }}</p>
</template>

<script setup>
import { ref } from 'vue'
const message = ref('')
</script>
```

## 🔧 Tools in This Project

1. **Vite**: Build tool (faster than Webpack)
2. **Vue Router**: Client-side routing
3. **Pinia**: State management (replacement for Vuex)
4. **TypeScript**: Type safety
5. **Vitest**: Unit testing
6. **Playwright**: E2E testing
7. **ESLint + Prettier**: Code quality

## 🎯 Next Steps

1. **Start the dev server**: `npm run dev`
2. **Explore the components**: Check `src/components/HelloWorld.vue`
3. **Check the router**: See `src/router/index.ts`
4. **Look at stores**: Check `src/stores/counter.ts`
5. **Modify App.vue**: Start building your app!

## 💡 Tips for React Developers

1. **Remember `.value`**: When using `ref()`, access with `.value` in script, but not in template
2. **No JSX**: Use templates instead, but JSX is supported if you prefer
3. **Scoped styles**: Styles in `<style scoped>` only apply to that component
4. **Directives**: Learn `v-if`, `v-for`, `v-model` - they're very powerful
5. **Composition API**: Similar to React Hooks, but with automatic reactivity

## 📖 Resources

- [Vue 3 Documentation](https://vuejs.org/)
- [Vue Router](https://router.vuejs.org/)
- [Pinia](https://pinia.vuejs.org/)
- [Vite](https://vite.dev/)

---

**Happy coding with Vue! 🚀**
