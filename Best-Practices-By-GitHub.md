## CSS Best Practices by GitHub

### Class Names
- Use class names that make it easy to understand what styles are being applied.
- Don't use class names that suggest the styles do one thing, but instead have hidden properties.
- Use presentational or functional class names and avoid tying class names for global styles to as specific page or feature.

Don't do this
```css
.bg-white {
  color: #111;
  background-color: #fff;
  border: #ccc;
}

.teams-side-panel {
  width: 330px;
  border-radius: 3px;
  border: 1px solid #ddd;
}
```

Do this
```css
.bg-white {
  background-color: #fff;
}

.box {
  border-radius: 3px;
  border: 1px solid #ddd;
}
```

### Chose Verbose Over Clever
- Don't prioritize being DRY if it means it's hard to read and understand, creates dependencies, or hides what the code is really doing.

Don't do this
```css
.box,
.card-wrapper .card > .card-chart-wrapper,
.avatar img {
  box-shadow: 1px 1px 4px 0 rgb(1, 1, 1);
}
```

Do this
```css
.box {
  box-shadow: 1px 1px 4px 0 rgb(1, 1, 1);
}

.card-chart-wrapper {
  box-shadow: 1px 1px 4px 0 rgb(1, 1, 1);
}

.avatar img {
  box-shadow: 1px 1px 4px 0 rgb(1, 1, 1);
}
```

### Components
- Separate structure and skin.
- Separate container and content.

Don't do this
```css
.btn {
  background: red;
  border: 2px solid black;
  margin-top: 20px;
}
```

Do this
```css
.btn {
  position: relative;
  display: inline-block;
  padding: 5px 16px;
}

.btn--primary {
  background: red;
  border: 2px solid black;
}

.specific-cta-wrapper {
  margin-top: 20px;
}
```

### Property Order
- For base styles, components and objects, follow the following property order:
  - positioning
  - box model
  - typography
  - visuals
  - misc

Don't do this
```css
.card {
  cursor: pointer;
  font-size: 16px;
  background: white;
  padding: 4px 6px;
  position: relative;
}
```

Do this
```css
.card {
  /* 1. Positioning */
  position: relative;
  /* 2. Box model */
  padding: 4px 6px;
  /* 3. Typography */
  font-size: 16px;
  /* 4. Visuals */
  background: white;
  /* Misc */
  cursor: pointer;
}
```

### Utilities
- Utilities should do one job well and one job only, are immutable, and on occasion are an acceptable approach to overriding component styles.
- Utility class-names should be transparent and clearly describe the job they do.

Don't do this
```css
.text-white {
  color: #fff;
  border: 2px solid #fff;
}

.rounded {
  border-radius: 10px;
  border-color: red;
}

.mt-20 {
  margin-top: 20px;
  margin-bottom: 20px;
}
```

Do this
```css
.text-white {
  color: #fff;
}

.rounded {
  border-radius: 10px;
}

.mt-20 {
  margin-top: 20px;
}
```