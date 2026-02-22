# Ship-Fast Components — Usage Guide

## Quick Start (3 Steps)

### 1. Copy the Design Tokens
Add `DESIGN-TOKENS.css` to your project's CSS:

```html
<link rel="stylesheet" href="path/to/DESIGN-TOKENS.css">
```

Or copy the CSS variables directly into your existing stylesheet.

### 2. Choose a Component
Browse the folders:
- `ui/` — Buttons, cards, badges, modals, toasts
- `forms/` — Multi-step wizard, file upload, inputs
- `admin/` — Stats cards, tables, navigation
- `layouts/` — Page shells, headers, footers

### 3. Copy-Paste
Open the component HTML file, copy everything, paste into your project. Done.

---

## Integration Methods

### Method A: Standalone HTML Pages
**Best for:** Landing pages, marketing sites, simple tools

1. Copy the component HTML file
2. Paste into your HTML
3. Adjust colors/text as needed

**Example:**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="DESIGN-TOKENS.css">
</head>
<body>
  <!-- Paste component here -->
</body>
</html>
```

---

### Method B: React/Vue/Svelte Projects
**Best for:** SPAs, web apps

1. Copy the HTML structure
2. Convert to JSX/Vue template/Svelte syntax
3. Copy the CSS into your component stylesheet

**React Example:**
```jsx
// Button.jsx
export function PrimaryButton({ children, onClick }) {
  return (
    <button 
      className="btn-primary" 
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

Then add the CSS from `ui/buttons.html` to your `Button.module.css`.

---

### Method C: Backend-Rendered (PHP, Rails, Django, etc.)
**Best for:** Server-side apps, CMS, e-commerce

1. Copy the component HTML
2. Convert to your template language (ERB, Blade, Jinja, etc.)
3. Include the CSS in your layout

**Rails Example:**
```erb
<!-- app/views/shared/_primary_button.html.erb -->
<button class="btn-primary">
  <%= content %>
</button>
```

---

## Customizing Components

### Change Colors
Edit `DESIGN-TOKENS.css`:
```css
:root {
  --primary-color: #your-brand-color;
  --primary-hover: #your-hover-color;
}
```

All components use these CSS variables automatically.

### Change Fonts
```css
:root {
  --font-family: "Your Font", sans-serif;
}
```

### Change Spacing
```css
:root {
  --space-md: 1.5rem; /* default is 1rem */
}
```

---

## Component-Specific Notes

### Multi-Step Form Wizard
**Located:** `forms/step-wizard.html`

**How to use:**
1. Copy the HTML structure
2. Add `.active` class to current step
3. Add `.completed` class to finished steps
4. Use JavaScript to toggle classes on next/prev

**JavaScript example:**
```javascript
function nextStep() {
  const currentStep = document.querySelector('.step.active');
  currentStep.classList.remove('active');
  currentStep.classList.add('completed');
  currentStep.nextElementSibling.classList.add('active');
}
```

---

### File Upload
**Located:** `forms/file-upload.html`

**Features:**
- Drag & drop
- File preview list
- Validation (file type, size)
- Remove uploaded files

**JavaScript included:** Look for the `<script>` tag in the component file.

**Customize validation:**
```javascript
const allowedTypes = ['image/jpeg', 'image/png', 'application/pdf'];
const maxSizeBytes = 5 * 1024 * 1024; // 5MB
```

---

### Modal
**Located:** `ui/modal.html`

**How to trigger:**
```javascript
function openModal() {
  document.getElementById('modal-id').style.display = 'flex';
}

function closeModal() {
  document.getElementById('modal-id').style.display = 'none';
}
```

**Keyboard support:** Press `Esc` to close (included in component JS).

**Click outside to close:** Included in component JS.

---

### Toast Notifications
**Located:** `ui/toast.html`

**How to trigger:**
```javascript
function showToast(message, type = 'success') {
  const toast = document.createElement('div');
  toast.className = `toast toast-${type}`;
  toast.textContent = message;
  document.body.appendChild(toast);
  
  // Auto-hide after 3 seconds
  setTimeout(() => {
    toast.classList.add('fade-out');
    setTimeout(() => toast.remove(), 300);
  }, 3000);
}

// Usage
showToast('Settings saved!', 'success');
showToast('Error occurred', 'error');
```

---

### Stats Cards (Dashboard)
**Located:** `admin/stats-cards.html`

**How to populate dynamically:**
```javascript
document.getElementById('active-users').textContent = '1,247';
document.getElementById('revenue').textContent = '$24.8K';
```

**Responsive:** Automatically stacks on mobile (<768px).

---

### Table with Modal
**Located:** `admin/table-with-modal.html`

**How it works:**
- Click a table row → opens detail modal
- Modal shows full record details
- Edit/Delete actions included

**Populate table:**
```javascript
const tableBody = document.getElementById('data-table-body');
data.forEach(row => {
  const tr = document.createElement('tr');
  tr.innerHTML = `
    <td>${row.name}</td>
    <td>${row.email}</td>
    <td>${row.status}</td>
    <td><button onclick="openDetailModal(${row.id})">View</button></td>
  `;
  tableBody.appendChild(tr);
});
```

---

## Browser Support

Tested and working on:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile Safari (iOS 13+)
- ✅ Chrome Android

**IE11:** Not supported (uses CSS variables, flexbox, modern JS).

---

## Accessibility Notes

Each component includes basic accessibility:
- Semantic HTML (`<button>`, `<nav>`, `<form>`, etc.)
- ARIA labels where needed
- Keyboard navigation (Tab, Enter, Esc)
- Focus states (`:focus-visible`)

**For production use:**
- Add unique IDs to form inputs
- Test with screen reader
- Ensure color contrast meets WCAG AA standards

---

## Performance Tips

### Keep CSS Minimal
Only include the CSS for components you're actually using. Don't load all 13 component stylesheets if you only need buttons.

### Lazy Load Modals
If you have multiple modals, only render them when triggered (not on page load).

### Optimize Images
If using file upload component, compress images before upload (use a library like `browser-image-compression`).

---

## Common Patterns

### Dashboard Layout
Combine these components:
1. Navigation (sidebar or top nav)
2. Stats Cards (KPIs at top)
3. Table with Modal (data below)

### Landing Page
Combine these components:
1. Hero section (from layouts/)
2. Feature cards (from ui/cards.html)
3. CTA buttons (from ui/buttons.html)

### Multi-Step Form
Combine these components:
1. Step Wizard (progress bar)
2. File Upload (document collection)
3. Toast (success message)

---

## Updating Components

When you receive updates (new components or improvements):

1. Check the `CHANGELOG.md` for what changed
2. Replace only the components you want to update
3. Test locally before pushing to production

**Backward compatible:** Updates won't break existing implementations.

---

## Need Help?

**Email:** [your-email]  
**Twitter:** [@el_krispy](https://twitter.com/el_krispy)  
**GitHub Issues:** https://github.com/Just-Krispy/ship-fast-components/issues

**Response time:** Usually within 24 hours.

---

## Examples

Check the `examples/` folder for:
- `showcase.html` — Live preview of all components
- `dashboard-example.html` — Full admin dashboard layout
- `landing-page-example.html` — Marketing site example

**Live showcase:** https://just-krispy.github.io/ship-fast-components/examples/showcase.html

---

**Now go ship something! 🚀**
