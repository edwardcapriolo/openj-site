# OpenJ Site Agent Guide

## Source Of Truth

- Edit pages under `docs/`, not generated files under `_site/`.
- The site is served with Jekyll using `docs/` as the source and `_site/` as the destination.
- Shared navigation lives in `docs/_includes/nav.html`.
- Navigation styling lives in `docs/assets/style.css`.
- Do not manually edit `_site/`; regenerate it with Jekyll when needed.

## Navigation Structure

The left navigation is organized in this order:

1. Start here
2. Reckoning
3. Getting Started
4. Supported models
5. Reckoning Functions
6. Reckoning Tools
7. Reckoning Components
8. Libraries and project-specific groups

Keep each group alphabetically ordered unless there is a clear workflow reason not to.

### Adding A Page To A Collapsible Group

Use the existing classes exactly:

```html
<details class="nav-group" {% if page.name == 'example.html' %}open{% endif %}>
  <summary>Group name <span class="nav-toggle"></span></summary>
  <a class="nav-child {% if page.name == 'example.html' %}active{% endif %}" href="example.html">Example</a>
</details>
```

Add the page name to the group `open` condition. Add `nav-child` to the link. The `nav-child` class supplies indentation and the active left border.

### Adding A Direct Function Or Feature Link

Direct links outside a `details` group need explicit styling in `docs/assets/style.css`. Add the new href to both selector lists:

```css
.nav a[href="example.html"] {
  padding-left: .9rem;
  border-left: 2px solid rgba(168,174,170,.2);
}

.nav a[href="example.html"]:hover,
.nav a[href="example.html"].active {
  border-left-color: var(--signal);
}
```

Do not assume a direct link will inherit the indentation used by `nav-child` links. The current CSS maintains explicit lists for direct function/tool/component links.

### Page Links

- Every dedicated model or feature page should have a corresponding navigation link if it is user-facing.
- Overview tables should link to dedicated detail pages when they exist.
- A feature with its own page should not be explained at length again on a model page. Link to the feature page and keep model pages focused on model-specific notes.
- Preserve the active-page condition using `page.name`.

## Page Style

- Follow the existing model-page template in `docs/qwen3.html` for model pages.
- Use the existing article layout, sidebar, code tabs, project cards, and table styles.
- Keep examples concise and executable. Do not document snapshot dependencies when a released version is available.
- Link code examples to real source files when possible.

## Verification

After navigation changes:

1. Check `docs/_includes/nav.html` for group order, `nav-child`, active conditions, and `open` conditions.
2. Check `docs/assets/style.css` for direct-link indentation and active-border selectors.
3. Search for the new page name in both files:

```bash
grep -n "example.html" docs/_includes/nav.html docs/assets/style.css
```

4. Build or serve the site from the repository root:

```bash
./serve-site.sh
```

5. Check the page at the expected URL and verify:
   - The correct navigation group is open.
   - The current page has the active style.
   - Sibling links have the same indentation.
   - No unrelated group moved or lost its styling.

When Airlock Browser is available, use the browser-enabled image to load the local site and inspect the rendered sidebar visually. Source inspection is not enough for navigation changes: verify indentation, active borders, group spacing, and responsive behavior in the rendered page.

When changing a shared selector list, inspect every direct navigation link. A CSS selector omission commonly produces an unindented or incorrectly highlighted menu item.
