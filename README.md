# 📊 Scroll Progress Indicator with Framer Motion

## 📌 Introduction

A Scroll Progress Indicator is a visual element that shows how much of a page has been scrolled.

As users move down the page, the progress bar grows. As they move back up, the progress bar shrinks.

This provides instant visual feedback about the user's current position on the page.

Commonly used in:

- Portfolio Websites
- Blogs
- Documentation Sites
- Landing Pages
- Creative Agency Websites

---

## 🎯 Features

This implementation supports:

- Real-time scroll tracking
- Smooth progress animation
- Spring-based motion
- Lightweight performance
- Responsive design
- Easy integration with Navbar

---

## 🧠 How It Works

Instead of manually calculating scroll percentage, Framer Motion provides a built-in hook called:

```tsx
useScroll()
```

# Process
## 📦 Installation 
npm install framer-motion

## Create Scroll Progress Component
```jsx
"use client";

import { motion, useScroll, useSpring } from "framer-motion";

export default function ScrollProgress() {
  const { scrollYProgress } = useScroll();

  const scaleX = useSpring(scrollYProgress, {
    stiffness: 100,
    damping: 25,
    mass: 0.2,
  });

  return (
    <motion.div
      className="absolute bottom-0 left-0 h-[2px] w-full origin-left"
      style={{
        scaleX,
        background:
          "linear-gradient(90deg,#06b6d4,#3b82f6,#8b5cf6)",
      }}
    />
  );
}
```

## Add to Navbar
```jsx
import ScrollProgress from "@/components/ScrollProgress";

export default function Navbar() {
  return (
    <nav className="fixed top-0 left-0 w-full z-50 backdrop-blur-md">
      <div className="container mx-auto">
        {/* Navigation Content */}
      </div>

      <ScrollProgress />
    </nav>
  );
}
```
## 🎨 Some Designs

### 🥇 Glowing Gradient Bar (Best Choice)

```tsx
"use client";

import { motion, useScroll, useSpring } from "framer-motion";

export default function ScrollProgress() {
  const { scrollYProgress } = useScroll();

  const scaleX = useSpring(scrollYProgress, {
    stiffness: 120,
    damping: 25,
  });

  return (
    <motion.div
      className="fixed top-0 left-0 right-0 h-[3px] origin-left z-[9999]"
      style={{
        scaleX,
        background:
          "linear-gradient(90deg,#06b6d4,#3b82f6,#8b5cf6)",
        boxShadow:
          "0 0 10px rgba(59,130,246,.5), 0 0 25px rgba(139,92,246,.4)",
      }}
    />
  );
}
```

---

### 🥈 Glass Progress Bar

```tsx
<div className="fixed top-0 left-0 w-full h-[4px] bg-white/5 backdrop-blur-xl z-[9999]">
  <motion.div
    className="h-full rounded-full"
    style={{
      scaleX,
      transformOrigin: "left",
      background:
        "linear-gradient(90deg,#ffffff,#60a5fa)",
    }}
  />
</div>
```

---

### 🥉 Aurora Bar (Awwwards Style)

```tsx
<motion.div
  className="fixed top-0 left-0 h-[3px] z-[9999] origin-left"
  style={{
    scaleX,
    background:
      "linear-gradient(90deg,#00f5ff,#7c3aed,#ec4899,#00f5ff)",
    backgroundSize: "300% 100%",
  }}
  animate={{
    backgroundPosition: ["0%", "100%"],
  }}
  transition={{
    repeat: Infinity,
    duration: 6,
    ease: "linear",
  }}
/>
```

---

### 🔥 Liquid Glow Progress

```tsx
<motion.div
  className="fixed top-0 left-0 h-[4px] rounded-full origin-left z-[9999]"
  style={{
    scaleX,
    background:
      "linear-gradient(90deg,#22d3ee,#3b82f6)",
    filter: "blur(0.5px)",
    boxShadow:
      "0 0 15px #22d3ee, 0 0 35px #3b82f6",
  }}
/>
```

---

### 🚀 Modern Pill Indicator

```tsx
<div className="absolute bottom-2 left-4 right-4 h-1 bg-white/10 rounded-full overflow-hidden">
  <motion.div
    className="h-full rounded-full"
    style={{
      scaleX,
      transformOrigin: "left",
      background:
        "linear-gradient(90deg,#06b6d4,#8b5cf6)",
    }}
  />
</div>
```

---

### 🌈 Rainbow Gradient Bar

```tsx
<motion.div
  className="fixed top-0 left-0 h-[3px] z-[9999] origin-left"
  style={{
    scaleX,
    background:
      "linear-gradient(90deg,#ef4444,#f59e0b,#eab308,#22c55e,#3b82f6,#8b5cf6)",
  }}
/>
```

---

### ✨ Minimal White Bar

```tsx
<motion.div
  className="fixed top-0 left-0 h-[2px] bg-white origin-left z-[9999]"
  style={{
    scaleX,
  }}
/>
```

---

### 🌌 Neon Blue Bar

```tsx
<motion.div
  className="fixed top-0 left-0 h-[3px] origin-left z-[9999]"
  style={{
    scaleX,
    background: "#3b82f6",
    boxShadow:
      "0 0 10px #3b82f6, 0 0 25px #3b82f6, 0 0 50px #3b82f6",
  }}
/>
```

---

### 💜 Purple Glow Bar

```tsx
<motion.div
  className="fixed top-0 left-0 h-[3px] origin-left z-[9999]"
  style={{
    scaleX,
    background: "#8b5cf6",
    boxShadow:
      "0 0 10px #8b5cf6, 0 0 25px #8b5cf6",
  }}
/>
```

---

### 🎯 Thin Professional Indicator

```tsx
<motion.div
  className="fixed top-0 left-0 h-[1px] bg-cyan-400 origin-left z-[9999]"
  style={{
    scaleX,
  }}
/>
```

---

### 🧊 Glassmorphism Glow Indicator

```tsx
<motion.div
  className="fixed top-0 left-0 h-[3px] rounded-full origin-left z-[9999]"
  style={{
    scaleX,
    background:
      "linear-gradient(90deg,#22d3ee,#3b82f6,#8b5cf6)",
    backdropFilter: "blur(12px)",
    boxShadow:
      "0 0 15px rgba(34,211,238,.4)",
  }}
/>
```

---

### 🚀 Premium Developer Portfolio Bar

```tsx
<motion.div
  className="fixed top-0 left-0 h-[2px] origin-left z-[9999]"
  style={{
    scaleX,
    background:
      "linear-gradient(90deg,#06b6d4,#3b82f6,#8b5cf6)",
    boxShadow:
      "0 0 8px rgba(59,130,246,.5)",
  }}
/>
```

