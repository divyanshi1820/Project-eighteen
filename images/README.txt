Put your photos in this folder, then point to them from the code:

- Cover photo (homepage background): assets/style.css → find the .cover rule
  near the top and follow the comment above it.
- Hero gallery (4 tiles under the cover): index.html → search for
  "hero-gallery-item" and follow the comment above that block.
- Project photos: index.html → inside the PROJECTS array, each project has a
  "figure" line. Replace the SVG placeholder with:
  <img src="images/your-photo.jpg" style="width:100%;height:100%;object-fit:cover;">
- Blog post photos: inside any blog/*.html file, add:
  <img src="../images/your-photo.jpg" style="width:100%; margin:24px 0;">

Keep file names simple: lowercase, no spaces (use dashes), e.g. cover-photo.jpg
