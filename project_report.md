# Project Report - Budget and Expense Tracker (Client-Side Architecture)

**Course**: Semester Project – Deliverable 1  
**Institution**: University of Sialkot  
**Department**: Software Engineering  
**Student Roll Number**: [insert here]  
**Student Name**: [insert here]  

---

## 1. Executive Summary & Design System

The **Budget and Expense Tracker** is a premium, client-side Single Page Application (SPA) built using **Vue 3** and **Vite**. The application follows modern user interface (UI) principles, utilizing a dark-mode theme, frosted-glass paneling (glassmorphism), vibrant gradients, and fluid CSS animations to provide an outstanding user experience.

### Key Technology Stack:
- **Core Framework**: Vue 3 (Composition API, `<script setup>` style architecture)
- **Scaffolding/Build Tool**: Vite (for rapid compilation and HMR)
- **Routing**: Vue Router (v4)
- **State Management**: Reactive state store synchronized with `localStorage` for cross-page persistence.
- **Icons**: Lucide Icons (`lucide-vue-next`) for modern vector iconography.
- **Styling**: Scoped custom CSS and a global Tailwind-free CSS variable design system defined in `src/assets/main.css`.

---

## 2. Component Architecture Tree

Below is the modular hierarchy mapping out the client-side component architecture for this application. Reusable leaf components reside in `src/components/`, while pages are located in `src/views/`.

```mermaid
graph TD
    App[App.vue] --> Navbar[Navbar.vue]
    App --> RouterView[RouterView]
    
    RouterView --> LoginView[views/LoginView.vue]
    RouterView --> RegisterView[views/RegisterView.vue]
    
    RouterView --> DashboardView[views/DashboardView.vue]
    DashboardView --> MetricCard1[components/MetricCard.vue - Balance]
    DashboardView --> MetricCard2[components/MetricCard.vue - Income]
    DashboardView --> MetricCard3[components/MetricCard.vue - Expense]
    DashboardView --> InteractiveChart[components/InteractiveChart.vue]
    DashboardView --> TransactionItemD[components/TransactionItem.vue]
    DashboardView --> TransactionFormD[components/TransactionForm.vue]
    
    RouterView --> TransactionsView[views/TransactionsView.vue]
    TransactionsView --> TransactionItemT[components/TransactionItem.vue]
    TransactionsView --> TransactionFormT[components/TransactionForm.vue]
    
    RouterView --> BudgetsView[views/BudgetsView.vue]
    BudgetsView --> BudgetProgress[components/BudgetProgress.vue]

    style App fill:#4f46e5,stroke:#fff,stroke-width:2px,color:#fff
    style RouterView fill:#7c3aed,stroke:#fff,stroke-width:1px,color:#fff
    style DashboardView fill:#2563eb,stroke:#fff,stroke-width:1px,color:#fff
    style TransactionsView fill:#2563eb,stroke:#fff,stroke-width:1px,color:#fff
    style BudgetsView fill:#2563eb,stroke:#fff,stroke-width:1px,color:#fff
```

### Component Details
1. **App.vue**: Base layout hosting animated CSS background blobs and global navigation wrapping.
2. **Navbar.vue**: Responsive nav element checking auth store and handling user sessions.
3. **MetricCard.vue**: Reusable stat viewer highlighting numerical cash inflows or outflows.
4. **InteractiveChart.vue**: Vector SVG-based charts render financial distributions inside parent pages.
5. **BudgetProgress.vue**: Multi-threshold progress metrics with color alerts and inline budget adjustments.
6. **TransactionItem.vue**: Specialized transactional record cards displaying data downward and emitting actions upward.
7. **TransactionForm.vue**: Add/Edit transaction control modal.

---

## 3. Router Configuration & Navigation Guards

The application utilizes **Vue Router** to transition views dynamically without refreshing the page. The route definitions enforce security through meta tags (`requiresAuth` and `guestOnly`).

```javascript
// From src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import { store } from '../store'
import LoginView from '../views/LoginView.vue'
import DashboardView from '../views/DashboardView.vue'
// (other imports...)

const routes = [
  {
    path: '/',
    redirect: '/dashboard'
  },
  {
    path: '/login',
    name: 'Login',
    component: LoginView,
    meta: { guestOnly: true }
  },
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: DashboardView,
    meta: { requiresAuth: true }
  }
  // (other routes...)
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// Navigation Guard protecting private pages
router.beforeEach((to, from, next) => {
  const isAuthenticated = store.user !== null

  if (to.matched.some(record => record.meta.requiresAuth)) {
    if (!isAuthenticated) {
      next({ name: 'Login' }) // Redirect unauthenticated users to login page
    } else {
      next()
    }
  } else if (to.matched.some(record => record.meta.guestOnly)) {
    if (isAuthenticated) {
      next({ name: 'Dashboard' }) // Redirect logged-in users away from Login/Register
    } else {
      next()
    }
  } else {
    next()
  }
})
```

---

## 4. Inter-Component Communication Details

### 4.1. Props Flow Downward (With Strict Type Safety)
Data is passed from parent views to child components. Type verification ensures correct format execution:

```html
<!-- Parent View (DashboardView.vue) passing transaction objects down -->
<TransactionItem 
  v-for="tx in recentTransactions" 
  :key="tx.id" 
  :transaction="tx"
  @edit="openEditModal"
  @delete="confirmDelete"
/>
```

```javascript
// Child Component (TransactionItem.vue) validating props structure
export default {
  props: {
    transaction: {
      type: Object,
      required: true,
      validator: (t) => {
        // Enforce strict property presence and type matching
        return t.id && 
               t.description && 
               typeof t.amount === 'number' && 
               t.type && 
               t.category && 
               t.date
      }
    }
  }
}
```

### 4.2. Emits Flow Upward (Custom Event Bubbling)
When user interaction modifies child elements, events bubble back up to the views:

```javascript
// Child Component (TransactionItem.vue) defining custom triggers
export default {
  emits: ['edit', 'delete'],
  setup(props, { emit }) {
    // When edit icon is clicked, the parent is notified with the full data object
    const triggerEdit = () => {
      emit('edit', props.transaction)
    }
    
    // When delete icon is clicked, the parent is notified with the unique transaction ID
    const triggerDelete = () => {
      emit('delete', props.transaction.id)
    }
  }
}
```

---

## 5. Verification & Running Instructions

To run this project locally, execute the following commands in your terminal:

```bash
# Navigate to the workspace directory
cd "C:\Users\cvirk\.gemini\antigravity\scratch\budget-and-expense-tracker"

# Install project dependencies
npm install

# Run the local development server (hosted on http://localhost:5173 by default)
npm run dev

# Compile production bundle
npm run build
```
