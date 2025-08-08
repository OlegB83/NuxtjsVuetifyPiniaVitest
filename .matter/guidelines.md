# Project Guidelines

The root directory of the web application is todolist-nuxtjs.

Write code in TypeScript and Vue.js 3, using Nuxt.js 3 as the framework. Use Pinia for state management and Vuetify as the component library.

Use Composition API with `<script setup>` syntax for new components, avoid Options API unless maintaining existing code.

For state management, use Pinia stores with the following structure:
- Define stores using `defineStore` with state, getters, and actions
- Import stores in components using `useTodoStore()` pattern
- Access store methods and state directly from the store instance

For styling:
- Use SCSS for custom styles (see assets/styles/main.scss)
- Leverage Vuetify's built-in classes and components
- Use Vuetify's grid system (v-row, v-col) for layout
- Prefer Vuetify components over custom HTML elements

Component structure:
- Use `<template>`, `<script>`, and `<style>` blocks in Vue Single File Components
- Import components using path aliases (@components, @stores)
- Use TypeScript for all script blocks

Testing:
- Use Vitest for unit testing
- Test files should be placed in the tests/ directory
- Test store logic and component behavior

Code style:
- Use 2 spaces for indentation
- Use double quotes for strings
- Follow Vue.js and Nuxt.js conventions
- Use proper TypeScript typing, avoid @ts-ignore when possible

For the tasks listed below, try using the corresponding library:
- UI Components: Vuetify 3
- Icons: Material Design Icons (@mdi/font)
- State Management: Pinia
- Testing: Vitest
- Routing: Nuxt.js built-in routing (pages/ directory)

Directory structure:
- components/ - Reusable Vue components
- pages/ - Route components (auto-generated routes by Nuxt)
- stores/ - Pinia store definitions
- assets/ - Static assets and styles
- plugins/ - Nuxt plugins for third-party libraries
- tests/ - Test files

When creating new components:
- Use PascalCase for component names
- Import and register components properly
- Use Vuetify components for consistent UI
- Implement proper TypeScript interfaces for props and data

For forms and user input:
- Use Vuetify form components (v-text-field, v-btn, etc.)
- Implement proper validation and error handling
- Use v-model for two-way data binding
- Show user feedback with v-snackbar or similar components
