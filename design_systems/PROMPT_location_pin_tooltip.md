# Prompt: Apply Location-Pin Tooltip (Hover) from index.html to Another Page

Use this prompt when you need to replicate the **tooltip-on-hover** behavior for location pins on a map (as in the “Places Where We Are Situated” section of `index.html`) on a different page.

---

## Instruction for implementation

**Apply the same tooltip-on-hover behavior used for the location pins on the map in `index.html` (section “Places Where We Are Situated”) to [describe the target page/section, e.g. “the map on the Contact Us page” or “the regional map in section X”].**

Replicate the following:

---

### 1. HTML structure for the map / pin container

- The **map container** must be a positioned parent (e.g. `position: relative`) so pins can be absolutely positioned over the map.
- Provide an **empty container** where pin elements will be injected (e.g. a `div` with an id like `eparchy_countries` or a target id you specify).
- The map image (or map canvas) and this pin container should be **siblings** inside the same wrapper (e.g. `.img-map-container`), with the pin container **above** the map in the DOM so pins can sit on top and receive hover/click.

Example structure (match this pattern on the target page):

```html
<div class="img-map-container">
    <div id="eparchy_countries"></div>
    <img src="..." class="w-100" alt="Map">
</div>
```

---

### 2. Markup for each location pin (for dynamic generation)

For each location/country, generate:

- A **wrapper** (e.g. `div`) that:
  - Has a **unique class or data attribute** for positioning (e.g. country alias: `india`, `usa`, `australia`, etc.).
  - Uses **`position: absolute`** and is positioned over the correct spot on the map (via CSS or inline styles).
  - Has **`cursor: pointer`** if the pin is also clickable.
  - Optionally has a class like **`open-country-offcanvas`** and **`data-id`** if you also want the same click-to-open-offcanvas behavior.

- **Inside** that wrapper, a **tooltip trigger** element (e.g. `span` or `button`) with:
  - **`data-bs-toggle="tooltip"`**
  - **`data-bs-placement="top"`** (or another placement if needed)
  - **`data-bs-title="<Country or location name>"`** (or `data-bs-title` set in JS)—this is the tooltip text on hover
  - **`data-bs-custom-class="location-tooltip"`** so the same tooltip styling applies
  - A class such as **`country-tooltips`** so you can re-initialize tooltips after dynamic insert (and optionally **`d-none d-lg-block`** if pins are hidden on small screens)

Example (one pin):

```html
<div data-id="india" class="india position-absolute open-country-offcanvas" type="button">
    <span class="country-tooltips d-none d-lg-block" type="button"
          data-bs-toggle="tooltip"
          data-bs-custom-class="location-tooltip"
          data-bs-placement="top"
          data-bs-title="India"></span>
</div>
```

If the target page uses **static HTML** (no API), create one such block per pin and set each `data-bs-title` and positioning class (e.g. `india`, `usa`) appropriately.

---

### 3. CSS required for tooltip and pins

- **Tooltip appearance** (same as `index.html`): use a custom class **`.location-tooltip`** applied via `data-bs-custom-class="location-tooltip"` and define:

```css
.location-tooltip {
  --bs-tooltip-bg: #dc3545;
  font-size: 18px;
  opacity: 1 !important;
}
```

- **Map container**: the wrapper that holds the map and the pin container must have **`position: relative`** and suitable dimensions so that absolute pin positions (e.g. `top`, `left`/`right` in %) make sense.

- **Each pin wrapper** (e.g. `.india`, `.usa`, `.australia`):  
  **`position: absolute`**, **`z-index: 1`**, **`cursor: pointer`**, and **percentage-based positioning** (e.g. `top`, `left` or `right`) so the pin sits over the correct region. Give the inner span a large enough hit area, e.g.:

```css
.img-map-container .india span {
  padding: 80% 5%;
  display: block;
}
```

Adjust the selector (e.g. `.india` → your own class) and the percentage positions to match your map and pin locations.

---

### 4. JavaScript: Bootstrap tooltips (and optional dynamic pins)

- **Bootstrap 5** must be loaded on the target page (same as `index.html`).

- **If pins are in the DOM on page load:**  
  Initialize tooltips once at document ready, e.g.:

```javascript
$(document).ready(function () {
  $('[data-bs-toggle="tooltip"]').tooltip();
});
```

or, for Bootstrap 5:

```javascript
var tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'));
tooltipTriggerList.map(function (tooltipTriggerEl) {
  return new bootstrap.Tooltip(tooltipTriggerEl);
});
```

- **If pins are injected dynamically** (e.g. after an API call):  
  After appending the pin HTML, **re-run tooltip initialization only for the new elements**, e.g.:

```javascript
var tooltipTriggerList = [].slice.call(document.querySelectorAll('.country-tooltips'));
var tooltipList = tooltipTriggerList.map(function (tooltipTriggerEl) {
  return new bootstrap.Tooltip(tooltipTriggerEl);
});
```

This matches the pattern in `assets/scripts/home.js` after building the country pins in `fetchEparchyCountries()`. Use the same approach on the target page after you inject the pin markup.

---

### 5. Dependencies

- **jQuery** (if you use the `$(document).ready` form).
- **Bootstrap 5** (CSS and JS), including the **Tooltip** component.
- The target page must load the same or equivalent CSS that defines **`.location-tooltip`** and the positioning for the pin wrappers.

---

### 6. Checklist for the target page

- [ ] Map area has a wrapper with `position: relative` and an empty div for pins.
- [ ] Each pin is a positioned element with a child that has `data-bs-toggle="tooltip"`, `data-bs-custom-class="location-tooltip"`, `data-bs-placement="top"`, and `data-bs-title="<label>"`.
- [ ] CSS includes `.location-tooltip` with `--bs-tooltip-bg: #dc3545` and `font-size: 18px`.
- [ ] Pin wrappers are absolutely positioned over the map (with correct classes or styles).
- [ ] Bootstrap Tooltip is initialized on load; if pins are added dynamically, tooltips are initialized again after inserting the new pins.

---

## Short one-paragraph prompt (copy-paste)

**Copy the following when asking to implement the feature on another page:**

---

Apply the same tooltip-on-hover behavior used for the location pins on the map in `index.html` (in the “Places Where We Are Situated” / “Worldwide Locations” section) to [TARGET PAGE OR SECTION]. Each pin must show a Bootstrap tooltip on hover with the location name. Implementation details: (1) Map container must be `position: relative` with an empty div for pins; (2) each pin is a wrapper with `position: absolute` and a child element that has `data-bs-toggle="tooltip"`, `data-bs-custom-class="location-tooltip"`, `data-bs-placement="top"`, and `data-bs-title` set to the location name; (3) add CSS for `.location-tooltip` with `--bs-tooltip-bg: #dc3545` and `font-size: 18px`; (4) initialize Bootstrap Tooltip for `[data-bs-toggle="tooltip"]` on page load, and if pins are added dynamically, call `new bootstrap.Tooltip(el)` for each new `.country-tooltips` element after appending them. Match the HTML structure and script pattern from `index.html` and `assets/scripts/home.js` (fetchEparchyCountries and tooltip init).

---

Replace `[TARGET PAGE OR SECTION]` with the actual page or section (e.g. “the map in the Contact Us page” or “the regional map in the About section”).
