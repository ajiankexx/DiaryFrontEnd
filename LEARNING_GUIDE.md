# TypeScript & Vue 3 Learning Guide

Welcome to your guide for learning TypeScript and Vue 3! This document explains the core concepts you need to understand the changes we are making to your project.

## 1. TypeScript Basics

TypeScript is "JavaScript with syntax for types." It helps you catch errors early (while coding, instead of while running the app).

### 1.1 Basic Types
In JavaScript, variables can change types. In TypeScript, we lock them down.

```typescript
// JavaScript
let count = 0;
count = "five"; // No error, but might cause bugs later

// TypeScript
let count: number = 0;
count = "five"; // Error: Type 'string' is not assignable to type 'number'.

let username: string = "Alice";
let isActive: boolean = true;
```

### 1.2 Interfaces
Interfaces describe the "shape" of an object. This is very useful for API responses and form data.

```typescript
interface User {
  id: number;
  name: string;
  email?: string; // '?' means optional
}

const user: User = {
  id: 1,
  name: "Bob"
  // email is missing, and that's okay because it's optional
};
```

## 2. Vue 3 Basics (Composition API)

You are already using the Composition API (`<script setup>`). Here's a refresher on the key parts.

### 2.1 Reactive State (`ref`)
`ref` creates a reactive variable. When it changes, the template updates.

```javascript
import { ref } from 'vue';

const count = ref(0); // count.value is 0

function increment() {
  count.value++; // Must use .value in script
}
```

### 2.2 Computed Properties
Use `computed` when a value depends on other values. It updates automatically.

```javascript
import { computed } from 'vue';

const doubleCount = computed(() => count.value * 2);
```

## 3. Vue + TypeScript Integration

When we combine them, we get powerful autocomplete and safety.

### 3.1 Typing `ref`
Sometimes TypeScript can guess the type (inference), but sometimes we need to be explicit.

```typescript
// TS infers 'number'
const count = ref(0);

// Explicitly saying this can be a string OR number
const id = ref<string | number>(123);

// Using an interface
const user = ref<User>({ id: 1, name: "Alice" });
```

### 3.2 Typing Props and Emits
In `<script setup lang="ts">`, we use generic arguments.

```typescript
<script setup lang="ts">
// Define Props
const props = defineProps<{
    title: string;
    likes?: number;
}>();

// Define Emits
const emit = defineEmits<{
    (e: 'update', value: number): void;
    (e: 'close'): void;
}>();
</script>
```

### 3.3 Event Handling
We can type DOM events to access properties safely.

```typescript
function handleChange(event: Event) {
    const target = event.target as HTMLInputElement;
    console.log(target.value);
}
```

## 4. Practical Example: Login Form

We will convert your `Login.vue` to use these concepts.

**Before (JS):**
```javascript
const form = ref({
  username: '',
  email: '',
  password: '',
});
```

**After (TS):**
```typescript
interface LoginForm {
  username: string;
  email: string;
  password: string;
}

const form = ref<LoginForm>({
  username: '',
  email: '',
  password: '',
});
```

This ensures `form.value` always has those three specific fields.
