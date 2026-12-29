# Shared Module Website Toolkit — Reference

## Purpose

Create a reusable neobrutalist design and conversion toolkit for module
tutorial websites and PowerPoint lecture slideshows.

## Reference implementation

The 3DIMD site is the starting point for the design, templates, conversion
processes and quality checks:

https://github.com/UOWpages/3DIMD_Site

Review its tutorial and lecture playbooks, template specifications, assets
and conversion scripts before extracting anything.

## Target modules

- XRMMI: https://github.com/UOWpages/XRMMI_Tutorial_Sheets_NeoBrutalist
- AIMD: https://github.com/UOWpages/AIMD_Tutorial_Sheets_NeoBrutalist

## Repository boundaries

- This repository will own reusable designs, templates, tools and guidance.
- Each module repository will retain its teaching content, media, navigation
  and independently published website.
- Keep tutorial and lecture systems separate, following the 3DIMD approach.
- Do not modify the existing module sites during the initial inventory.

## Initial workflow

1. Inventory source HTML, documents, PowerPoints, media and existing URLs.
2. Identify authoritative sources, missing materials and migration risks.
3. Propose a pilot tutorial and lecture.
4. Extract and generalise only what the pilot needs.
5. Review the pilot before deciding how to package and version the toolkit.

## Quality principles

- Preserve instructional meaning, content order, media and existing links.
- Treat automated conversion as a starting point requiring human review.
- Check accessibility, navigation, responsive layout and GitHub Pages paths.
- Ensure regeneration cannot silently overwrite reviewed manual edits.
- Pin shared releases so updates do not unexpectedly change existing sites.
- Keep each original lecture slide available in an expandable reference section.
- Use yellow slide emphasis as guidance for conceptual `h3-detail` groups,
  following 3DIMD's styling and indentation without promoting every highlight
  to a heading.
- Use source slide text size, color and list markers to guide conceptual
  nesting. Keep numbered and bulleted groups together, preserve meaningful
  color distinctions with readable contrast, and retain relevant images and
  diagrams alongside their structured text.

## Recovering Gyazo images

For future tutorial and lecture conversions, use the local Gyazo backup at
`D:\Backups\Gyazo Backup` rather than depending on Gyazo:

1. Inventory Gyazo links and embedded images, and extract their image IDs.
2. Find matching files in the backup, including its ZIP archives if needed.
   Copy them into the target module repository's images folder, retaining their
   filenames. Verify the copies and do not overwrite a different existing file.
3. Use the local images in the converted page with the 3DIMD thumbnail styling
   and click-to-expand behaviour. If an existing thumbnail matches the recovered
   image, reuse it and open the local full-size image rather than displaying a
   duplicate. Check that the page's image viewer supports this behaviour.
4. Comment out the corresponding original Gyazo links in the converted HTML for
   traceability; do not leave recovered images dependent on external Gyazo URLs.
   Preserve descriptive link text where it conveys instructional meaning.
5. If an image cannot be found, retain its original reference and report the
   missing ID for review; do not silently remove or substitute content.
6. Verify local paths, thumbnail display and image expansion, including within
   the module site shell. Review image descriptions for accessibility.
