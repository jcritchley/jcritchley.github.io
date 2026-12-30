# Modernization Guide for Subpages

## Overview
This guide provides instructions for modernizing the remaining 22 subpages to match the new design system established in `sidewalk_widths-modern.html`.

## Current Status
- ✅ `style-new.css` created with all shared styles
- ✅ `sidewalk_widths-modern.html` created as template
- ✅ Shared CSS includes: navbar, content layout, typography, footer, ripple effect

## Pages to Modernize

### Simple Pages (20 pages - use standard template):
1. `ratiocity_year2.html` - Ratio.City Year 2
2. `dev_opportunity.html` - Development Opportunity
3. `ratiocity.html` - Ratio.City First 8 Months
4. `hacolp.html` - Historical Atlas of Canada
5. `lostrivers.html` - Lost Rivers of Toronto Pilot
6. `lightsaverinv.html` - Lightsavers LED & Connected Streetlight Inventory
7. `ns_residential.html` - Nova Scotia Residential Dwelling
8. `gghadensity.html` - Visualizing Density
9. `3dzone.html` - Toronto 3D Zoning By-law Map
10. `tocore.html` - TOcore
11. `ontsoils.html` - Ontario Soils By-laws
12. `height.html` - Toronto Interactive Building Height Map
13. `laneways.html` - The Laneway Project
14. `twbr.html` - Toronto Ward Boundary Review
15. `gtha.html` - GTHA Municipalities
16. `vwbr.html` - Vaughan Ward Boundary Review
17. `fred.html` - Fredericton Street Age
18. `wind.html` - Visualizing Canadian Wind Potential
19. `nsslr.html` - Nova Scotia Sea Level Incursion
20. `todot.html` - Toronto 2006 DOT Density

### Complex Pages (3 pages - require special handling):
1. `languages_spt.html` - Has AI2HTML artboards with custom fonts
2. `montreal_market.html` - Has numbered processing steps
3. `ratiocity_linked.html` - May have special requirements

## Modernization Steps

### Step 1: Create New Branch
```bash
git checkout -b modernize-subpages
```

### Step 2: For Each Simple Page

#### 2.1 Copy the Template Structure
Use `sidewalk_widths-modern.html` as the base template:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="">
  <meta name="author" content="">
  <link rel="shortcut icon" href="assets/ico/favicon.ico">
  
  <title>[PAGE TITLE]</title>
  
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
  <!-- Navbar -->
  <div class="navbar" role="navigation">
    <div class="container">
      <div class="navbar-header">
        <a class="navbar-brand" href="index.html" style="margin-left:5px;max-width:50px">JONATHAN CRITCHLEY</a>
      </div>
      <div class="navbar-right">
        <ul class="nav">
          <li class="active"><a href="index.html">Home</a></li>
        </ul>
      </div>
    </div>
  </div>

  <section id="works"></section>
  
  <main>
    <div class="content-container">
      <div class="row centered mt mb">
        <div class="col-lg-8 col-lg-offset-2">
          <h1>[PAGE TITLE]</h1>
          <br>
          <h3 class="lead">[LEAD TEXT]</h3>
          
          [CONTENT GOES HERE]
        </div>

        [IMAGE SECTIONS GO HERE]
      </div>
    </div>
  </main>
  
  <footer id="social">
    <div class="footer-content">
      <a href="mailto:jonathan.critchley@me.com" aria-label="Email"><i class="ph ph-envelope-simple"></i></a>
      <a href="https://twitter.com/jcritchley_" target="_blank" rel="noopener noreferrer" aria-label="Twitter"><i class="ph ph-twitter-logo"></i></a>
    </div>
  </footer>

  <script>
    // Map marker ripple effect on click - anywhere on page
    document.addEventListener('DOMContentLoaded', function() {
      document.addEventListener('click', function(e) {
        const ripple = document.createElement('span');
        ripple.className = 'map-ripple';
        ripple.style.left = e.clientX + 'px';
        ripple.style.top = e.clientY + 'px';

        document.body.appendChild(ripple);

        setTimeout(() => {
          ripple.remove();
        }, 600);
      });
    });
  </script>
</body>
</html>
```

#### 2.2 Content Structure
Replace `[CONTENT GOES HERE]` with the actual content from the original page:

```html
<h3 class="lead">[Lead paragraph - keep hyperlinks]</h3>

<p>[Regular paragraph]</p>

<p><b>Referenced in:</b></p>
<ul>
  <li>[Reference item with hyperlink]</li>
  <li>[Reference item with hyperlink]</li>
</ul>
```

#### 2.3 Image Sections
Use these patterns for images:

**Single full-width image:**
```html
<div class="col-lg-10 col-lg-offset-1 mt" style="margin-top: 0px">
  <br>
  <img class="img-responsive" src="[IMAGE_PATH]" alt="[DESCRIPTION]" loading="lazy">
  <br>
</div>
```

**Two-column images:**
```html
<div class="col-lg-12">
  <div class="row">
    <div class="col-md-6">
      <p style="text-align: center;"></p>
      <img class="img-responsive" src="[IMAGE_PATH]" alt="[DESCRIPTION]" loading="lazy">
      <br>
    </div>
    <div class="col-md-6">
      <p style="text-align: center;"></p>
      <img class="img-responsive" src="[IMAGE_PATH]" alt="[DESCRIPTION]" loading="lazy">
      <br>
    </div>
  </div>
</div>
```

**Multiple full-width images:**
```html
<div class="col-lg-10 col-lg-offset-1 mt" style="margin-top: 0px">
  <br>
  <img class="img-responsive" src="[IMAGE_PATH]" alt="[DESCRIPTION]" loading="lazy">
  <br>
</div>

<div class="col-lg-10 col-lg-offset-1 mt" style="margin-top: 0px">
  <br>
  <img class="img-responsive" src="[IMAGE_PATH]" alt="[DESCRIPTION]" loading="lazy">
  <br>
</div>
```

### Step 3: Handle Complex Pages

#### For `languages_spt.html`:
- Keep the AI2HTML artboard structure
- Keep the custom CSS for artboards
- Keep the custom JavaScript resizer
- Only update the navbar and footer structure
- Keep all custom fonts and styling

#### For `montreal_market.html`:
- Keep the numbered processing steps structure
- Keep the h2/h4/h6 heading hierarchy
- Update navbar and footer only
- Keep all custom styling for steps

#### For `ratiocity_linked.html`:
- Review the page structure first
- If it has special requirements, preserve them
- Otherwise, use the standard template

### Step 4: Testing Checklist

For each modernized page:
- [ ] Page loads without errors
- [ ] All images display correctly
- [ ] All hyperlinks work (internal and external)
- [ ] Responsive layout works on mobile
- [ ] Navbar displays correctly
- [ ] Footer displays correctly
- [ ] Ripple animation works on click
- [ ] No console errors
- [ ] Page validates (HTML/CSS)

### Step 5: Commit Changes

```bash
git add [page-name].html
git commit -m "Modernize [page-name].html

- Remove Bootstrap, jQuery, Font Awesome
- Use Phosphor icons
- Use modern stylesheet (style-new.css)
- Preserve all content and hyperlinks
- Add ripple click animation"
```

### Step 6: Push Changes

```bash
git push origin modernize-subpages
```

## Key Principles

### What to Preserve:
- ✅ All text content (exact)
- ✅ All hyperlinks (keep them)
- ✅ All image paths (exact)
- ✅ All external links
- ✅ Custom functionality (for complex pages)

### What to Remove:
- ❌ Bootstrap CSS/JS
- ❌ jQuery
- ❌ Font Awesome
- ❌ Google Analytics (old version)
- ❌ Old template structure

### What to Add:
- ✅ Phosphor icons
- ✅ Google Fonts - Inter
- ✅ Modern stylesheet link
- ✅ Ripple click animation
- ✅ Proper ARIA labels
- ✅ Loading="lazy" on images

## Common Issues to Watch For

1. **Hyperlinks**: Keep all original hyperlinks, just style them with the muted green color
2. **Images**: Ensure all image paths are preserved exactly
3. **Custom CSS**: For complex pages, preserve custom CSS in a separate `<style>` block
4. **JavaScript**: Preserve custom JavaScript functionality
5. **Responsive**: Test on mobile devices

## Example: Converting a Simple Page

**Original:**
```html
<div class="col-lg-8 col-lg-offset-2">
  <h1>Project Title</h1>
  <h3 class="lead">Description with <a href="...">links</a></h3>
  <p>More content</p>
</div>
```

**Modernized:**
```html
<div class="col-lg-8 col-lg-offset-2">
  <h1>Project Title</h1>
  <br>
  <h3 class="lead">Description with <a href="...">links</a></h3>
  <p>More content</p>
</div>
```

The content structure stays the same, just wrapped in the modern template.

## Next Steps

1. Create new branch: `modernize-subpages`
2. Modernize pages one at a time
3. Test each page before moving to the next
4. Commit changes frequently
5. Push when all pages are complete

## Resources

- Template: `sidewalk_widths-modern.html`
- Shared CSS: `assets/css/style-new.css`
- Original pages: Review each page for custom requirements
- Test in browser: Open each page to verify it works
