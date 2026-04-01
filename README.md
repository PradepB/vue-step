# 🚀 Vue Flow Stepper Component

A reusable **vertical stepper component** built with Vue 3 + TypeScript.
It supports **active steps, completed states, and dynamic content using slots**.

---

## ✨ Features

* ✅ Vertical step flow UI
* ✅ Active step highlighting
* ✅ Dynamic content via slots
* ✅ Clean and reusable architecture
* ✅ TypeScript support
---

## 📂 Project Structure

```
src/
 ├── components/
 │    ├── Step.vue      # Presentational step component
 │    ├── Stepper.vue   # Parent controller component
```

---

## 🧠 Architecture

### 🔹 Step.vue

* Pure UI component
* Receives props like `title`, `isActive`, `isCompleted`
* Uses **slots** to render dynamic content

### 🔹 Stepper.vue

* Manages state (`activeStepId`)
* Handles step navigation
* Injects content into `Step` via slots
---
