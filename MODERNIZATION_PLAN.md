# Modernization Plan for Subpages

## Overview
This document outlines the approach for modernizing the subpages linked from index.html while preserving customizations where they exist.

## Current State
- **Modernized**: `index.html` (using semantic HTML5, responsive CSS Grid, Phosphor icons)
- **Legacy**: All subpages using Bootstrap 3, jQuery, Font Awesome, and old template structure

## Pages to Modernize
Based on index.html links, the following pages need modernization:

### Pages Referenced from Main Portfolio Grid (23 pages):
1. `sidewalk_widths.html` - Toronto Sidewalk Widths
2. `ratiocity_year2.html` - Ratio.City Year 2
3. `dev_opportunity.html` - Development Opportunity
4. `ratiocity.html` - Ratio.City First 8 Months
5. `languages_spt.html` - Social Planning Toronto Language Map
6. `montreal_market.html` - Montréal Market Vendors ca 1880
7. `hacolp.html` - Historical Atlas of Canada
8. `lostrivers.html` - Lost Rivers of Toronto Pilot
9. `lightsaverinv.html` - Lightsavers LED & Connected Streetlight Inventory
10. `ns_residential.html` - Nova Scotia Residential Dwelling
11. `gghadensity.html` - Visualizing Density
12. `3dzone.html` - Toronto 3D Zoning By-law Map
13. `tocore.html` - TOcore
14. `ontsoils.html` - Ontario Soils By-laws
15. `height.html` - Toronto Interactive Building Height Map
16. `laneways.html` - The Laneway Project
17. `twbr.html` - Toronto Ward Boundary Review
18. `gtha.html` - GTHA Municipalities
19. `vwbr.html` - Vaughan Ward Boundary Review
20. `fred.html` - Fredericton Street Age
21. `wind.html` - Visualizing Canadian Wind Potential
22. `nsslr.html` - Nova Scotia Sea Level Incursion
23. `todot.html` - Toronto 2006 DOT Density

### Additional Pages (not in main grid but may be linked):
- `fred.html`
- `gtha.html`
- `height_full.html`
- `kingpilot_v2.1.html`
- `ns_residential_full.html`
- `nsslr.html`
- `ratiocity_linked.html`
- `todot.html`
- `TOHeight_post.html`
- `tozone_cromulon.html`
- `TOZone.html`
- `twbr.html`
- `vwbr.html`
- `wind.html`

## Standard Template Structure

### Modern Template (based on index.html):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Page description">
  <meta name="author" content="Jonathan Critchley">
  <link rel="shortcut icon" href="assets/ico/favicon.ico">
  
  <title>Page Title - Jonathan Critchley</title>
  
  <!-- Phosphor Icons -->
  <link rel="stylesheet" href="https://unpkg.com/@phosphor-icons/web@2.1.1/src/regular/style.css">
  
  <!-- Google Fonts - Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  
  <!-- Modern stylesheet -->
  <link href="assets/css/style-new.css" rel="stylesheet">
</head>

<body>
  <header>
    <h2>JONATHAN CRITCHLEY</h2>
    <h5>Maps - Data Viz - Design</h5>
    <nav aria-label="Back to portfolio">
      <a href="index.html" class="nav-btn">← Back to Portfolio</a>
    </nav>
  </header>

  <main>
    <section class="project-detail">
      <article class="project-content">
        <h1>Project Title</h1>
        
        <p class="lead">Project description/lead text</p>
        
        <!-- Additional content sections -->
        
        <div class="image-gallery">
          <img src="assets/img/path/to/image.jpg" alt="Description" loading="lazy">
        </div>
      </article>
    </section>
  </main>

  <footer class="social-footer">
    <div class="social-links">
      <a href="mailto:jonathan.critchley@me.com" aria-label="Email">
        <i class="ph ph-envelope"></i>
      </a>
      <a href="https://twitter.com/Afrikanadese" target="_blank" rel="noopener" aria-label="Twitter">
        <i class="ph ph-twitter-logo"></i>
      </a>
    </div>
  </footer>
</body>
</html>
```

## Customization Analysis

### Pages with Special Requirements:

#### 1. `languages_spt.html`
- **Custom elements**: AI2HTML artboards with absolute positioning
- **Custom CSS**: Complex artboard styling with custom fonts (ITC Franklin Gothic)
- **Custom JS**: Resizer script for responsive artboards
- **Approach**: Preserve all custom CSS and JS, update template structure only

#### 2. `montreal_market.html`
- **Custom elements**: Numbered processing steps with h2/h4/h6 headings
- **Custom CSS**: Centered images with min-width constraints
- **Approach**: Convert to semantic structure while preserving step numbering

#### 3. `ratiocity_year2.html`
- **Custom elements**: Multiple sections with different column layouts
- **Custom CSS**: Various column widths and offsets
- **Approach**: Use CSS Grid for layout, preserve section structure

#### 4. `template.html` (reference)
- **Custom elements**: Image viewer with thumbnails
- **Custom JS**: jQuery-based image switching
- **Approach**: Modernize to vanilla JS if used elsewhere

## CSS Modernization Strategy

### New CSS Additions for `style-new.css`:

```css
/* Project detail page styles */
.project-detail {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.project-content h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.project-content .lead {
  font-size: 1.25rem;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 2rem;
}

.image-gallery {
  display: grid;
  gap: 2rem;
  margin: 3rem 0;
}

.image-gallery img {
  width: 100%;
  height: auto;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* Two-column image layout */
.image-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin: 2rem 0;
}

/* Back button */
.back-nav {
  margin-bottom: 2rem;
}

.back-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  background: var(--accent-color);
  color: white;
  text-decoration: none;
  border-radius: 6px;
  font-weight: 500;
  transition: background 0.2s;
}

.back-btn:hover {
  background: var(--accent-color-dark);
}

/* Social footer */
.social-footer {
  margin-top: 4rem;
  padding: 2rem 0;
  text-align: center;
  border-top: 1px solid var(--border-color);
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 2rem;
}

.social-links a {
  color: var(--text-secondary);
  font-size: 1.5rem;
  transition: color 0.2s;
}

.social-links a:hover {
  color: var(--accent-color);
}

/* Processing steps (for montreal_market.html) */
.processing-step {
  margin-bottom: 2rem;
}

.processing-step h2 {
  font-size: 1.75rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.processing-step h4 {
  font-size: 1.25rem;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 1rem;
}

.processing-step h6 {
  font-size: 0.9rem;
  font-weight: 400;
  color: var(--text-muted);
  font-style: italic;
  margin-bottom: 1rem;
}
```

## Migration Steps

### Phase 1: Create Modern Template
1. Create `template-modern.html` with the standard structure
2. Add necessary CSS to `style-new.css`
3. Test template with a sample page

### Phase 2: Migrate Standard Pages (20 pages)
For each page (starting with simplest):
1. Read existing page to understand content structure
2. Identify any custom elements or scripts
3. Convert to modern template structure
4. Preserve all text, links, and image paths
5. Update CSS classes to modern equivalents
6. Test in browser

### Phase 3: Handle Custom Pages
For pages with special requirements:
1. Preserve custom CSS in `<style>` blocks or external files
2. Preserve custom JavaScript
3. Update only the template structure (header, footer, navigation)
4. Test thoroughly to ensure custom functionality still works

### Phase 4: Update Old Template
1. Update `template.html` to point to modern version
2. Add deprecation notice
3. Keep original for reference until all pages migrated

## Specific Page Considerations

### Simple Pages (Standard Template):
- `sidewalk_widths.html`
- `dev_opportunity.html`
- `ratiocity.html`
- `hacolp.html`
- `lostrivers.html`
- `lightsaverinv.html`
- `ns_residential.html`
- `gghadensity.html`
- `3dzone.html`
- `tocore.html`
- `ontsoils.html`
- `height.html`
- `laneways.html`
- `twbr.html`
- `gtha.html`
- `vwbr.html`
- `fred.html`
- `wind.html`
- `nsslr.html`
- `todot.html`

### Complex Pages (Require Custom Handling):
- `languages_spt.html` - Preserve AI2HTML artboards and custom fonts
- `montreal_market.html` - Preserve processing step structure
- `ratiocity_year2.html` - Multiple sections with varied layouts

### Additional Considerations:

#### Image Paths
- All image paths must remain exactly as they are
- Ensure `loading="lazy"` attribute is added to images
- Preserve alt text and update if missing

#### Links
- Preserve all external links exactly
- Add `target="_blank" rel="noopener"` to external links
- Preserve internal navigation structure

#### Scripts
- Remove jQuery and Bootstrap dependencies
- Replace any jQuery-dependent functionality with vanilla JS
- Preserve Google Analytics if needed (update to GA4)

#### Responsive Images
- Add proper width/height attributes where possible
- Use CSS for responsive behavior instead of Bootstrap classes
- Test on mobile devices

## Testing Checklist

For each migrated page:
- [ ] Page loads without errors
- [ ] All images display correctly
- [ ] All links work (internal and external)
- [ ] Responsive layout works on mobile
- [ ] Navigation back to index works
- [ ] Social footer displays correctly
- [ ] Custom functionality (if any) still works
- [ ] No console errors
- [ ] Page validates (HTML/CSS)

## Timeline Estimate

- **Phase 1** (Template creation): 2-3 hours
- **Phase 2** (Simple pages - 20 pages): 1-2 hours per page = 20-40 hours
- **Phase 3** (Complex pages - 3 pages): 3-4 hours per page = 9-16 hours
- **Phase 4** (Old template update): 1 hour
- **Testing & QA**: 10-15 hours

**Total Estimate**: 42-75 hours

## Risk Mitigation

1. **Preserve originals**: Keep all original files until modernization is complete
2. **Incremental migration**: Migrate and test one page at a time
3. **Browser testing**: Test on multiple browsers (Chrome, Firefox, Safari)
4. **Mobile testing**: Test on various screen sizes
5. **Backup**: Create git branch for modernization work
6. **Rollback plan**: Keep old CSS and template files accessible

## Next Steps

1. ✅ Create modern stylesheet (`style-new.css`) - **COMPLETED**
2. ✅ Commit `style-new.css` to repository - **COMPLETED**
3. Review and approve this plan
4. Create modern template (`template-modern.html`)
5. Start with simplest page (`sidewalk_widths.html`)
6. Migrate pages incrementally
7. Test thoroughly
8. Update documentation

## Current Status

- **Completed**: `style-new.css` created and committed (commit `9cb07b1`)
- **Ready**: `index.html` now references `style-new.css` and should render correctly
- **Next**: Modernize subpages using the new stylesheet

## Notes for Future Migrations

When modernizing other pages:
- Use `style-new.css` as the primary stylesheet
- Remove Bootstrap, jQuery, and Font Awesome dependencies
- Use Phosphor icons instead of Font Awesome
- Preserve all custom functionality (especially for complex pages)
- Test each page thoroughly before moving to the next
- Keep original files until modernization is complete and tested
