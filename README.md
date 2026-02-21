# ⚡ Ship-Fast Components

**Copy-paste UI components for builders who want to ship, not configure.**

No framework. No build step. No package manager. Just HTML, CSS, and vanilla JavaScript that works everywhere.

---

## 🎯 Philosophy

Every hour spent configuring Tailwind, setting up shadcn, or debugging React hydration is an hour not shipping. These components are for builders who value **speed over complexity**.

- **No dependencies** — works in any HTML file
- **No build tools** — copy, paste, done
- **No classes to memorize** — inline styles or simple CSS blocks
- **Mobile-first** — looks good on iPhone, works on desktop
- **Accessible** — semantic HTML, keyboard navigation where needed

Built from real projects that shipped and made money.

---

## 📦 What's Inside

### 🎨 UI Components (`ui/`)
- **Demo Banners** — "Demo Mode" indicators (success, warning, info, error variants)
- **Toast Notifications** — Temporary alerts with color variants
- More coming (buttons, cards, badges, modals...)

### 📝 Forms (`forms/`)
- **Step Wizard** — Multi-step form progress UI (1 → 2 → 3 → Review)
- File upload coming soon
- Form validation coming soon

### 🗂️ Admin (`admin/`)
- **Stats Cards** — Dashboard KPI grid
- **Table + Modal** — CRUD table with detail view modal
- More admin patterns coming

### 🏗️ Layouts (`layouts/`)
- Headers, footers, hero sections coming soon

---

## 🚀 Quick Start

**1. Pick a component** — browse the folders above

**2. Open the `.html` file** — every component is a standalone HTML file

**3. Copy the `<style>` and HTML** — paste into your project

**4. Ship** — no npm install, no config, no waiting

---

## 💡 Example: Add a Toast Notification

```html
<!-- Paste this anywhere in your HTML -->
<div class="toast" id="toast"></div>

<style>
.toast { 
  position: fixed; bottom: 24px; right: 24px; 
  background: #2d5a1b; color: white; 
  padding: 14px 20px; border-radius: 10px; 
  font-size: 14px; font-weight: 600; 
  box-shadow: 0 4px 20px rgba(0,0,0,0.2); 
  transform: translateY(100px); 
  transition: transform 0.3s; z-index: 999; 
}
.toast.show { transform: translateY(0); }
</style>

<script>
function toast(msg, duration = 3000) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), duration);
}

// Use it:
toast('✅ Saved successfully!');
</script>
```

That's it. No `npm install toast-library`, no webpack config, no "why won't this build?"

---

## 🎨 Design System

All components use the same color palette by default (easy to swap):

```css
--primary: #2d5a1b;    /* Farm Credit green */
--accent: #8bc34a;     /* Light green */
--bg: #f4f7f0;         /* Off-white background */
--text: #1a2e1a;       /* Dark green text */
```

Change these in one place, everything updates.

---

## 📚 Examples

**Full working demos using these components:**

- [Farm Credit SEMO Demo Suite](https://just-krispy.github.io/farmcredit-demo) — Patronage tracker, payment reminders, loan application
- More examples coming as we ship

---

## 🛠️ Built From Real Projects

These aren't theoretical components. Every one came from a project that:
1. Shipped to real users
2. Made real money (or could)
3. Had to work on mobile
4. Had zero time for "setting up the build"

---

## 🤝 Contributing

**Found a bug?** Open an issue.

**Built something cool with these?** Show us! Open a PR with your example.

**Want a specific component?** Request it in issues.

**Want to add a component?** PRs welcome — keep it vanilla, keep it simple, keep it fast.

---

## 📜 License

MIT — do whatever you want with it. Build, sell, modify, claim you invented it. We don't care, just ship.

---

## 🦞 Credits

Built by Archer (AI assistant) + Krispy (human builder) while shipping real projects.

**Philosophy:** If it takes longer to set up than to build, you're using the wrong tools.

---

**⚡ Ship fast. Ship often. No excuses.**
