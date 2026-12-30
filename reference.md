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

## Lecture conversion: speaker notes and navigation

1. Inventory speaker-note text and media links by source slide, including
   Gyazo IDs. Recover media using [Recovering Gyazo images](#recovering-gyazo-images);
   search for every matching filename extension, including images, GIFs and
   videos. Verify each file against the source context before placing it.
2. Embed recovered media in the corresponding speaker-notes section, in source
   order. When an ID has multiple relevant formats, such as a still image and
   a GIF or video, or both a GIF and MP4, retain and embed each format rather
   than deduplicating them. Keep recovered original links as HTML comments;
   preserve unresolved references and report missing files.
3. Match speaker-note images to existing lecture media styling and the video
   presentation: avoid white wrapper gaps or extra bands above or below images,
   preserve aspect ratios and provide meaningful alt text and keyboard-accessible
   enlargement. Label GIFs and videos consistently, for example “GIF version”
   and “Video version”; videos must have playback controls. Arrange media
   horizontally when room permits and wrap responsively as the available width
   contracts, including in the mobile site shell.
4. Provide a compact slide-number selector integrated with the counter, such
   as `1/41`. Its neobrutalist popup should match the counter's width, open
   upward and scroll through the slide numbers. Support keyboard selection,
   focus, dismissal and the current-slide indication. Preserve previous/next
   controls, arrow-key navigation, slide titles, boundaries and the
   no-JavaScript slide fallback; pause playing note videos on slide changes.

Verify note links and media order against the source deck, local file copies,
all available formats, labels, thumbnail appearance and expansion, and video
playback. Test the selector and responsive layout in direct and shell views on
desktop and mobile, including resizing, keyboard, mouse and touch. Report
missing originals, untested media and outstanding human instructional, visual
and accessibility review.

## Tutorial conversion and source fidelity

1. Inventory the published page, legacy material and all relevant Word
   versions before converting. Compare their text, links, images and task
   order; do not assume a filename suffix makes a version authoritative.
   Record missing sources and meaningful differences.
2. Keep published instructions and relevant source-version differences in
   context. Label conflicting or additional wording by source instead of
   silently replacing it. Preserve instructional order; if a correction is
   necessary, explain the source and the change in context and flag it for
   review. Do not silently overwrite a reviewed pilot when regenerating.
3. Recover hierarchy from Word list levels, numbering definitions and
   restart settings when HTML lists are incomplete or invalid. Match each
   instruction to its source and verify the resulting sequence. Nest real
   list items, not empty placeholder parents. Render the first three levels
   as decimal, lower-alpha and lower-roman, with equal indentation and compact
   spacing. Where the source needs deeper levels, retain their intended
   markers; the AIMD pilots use decimal and lower-alpha for levels four and
   five. Preserve meaningful source highlights with readable contrast.
4. Keep screenshots immediately below the instructions they illustrate.
   Use in-context 3DIMD video components, verified video titles and original
   URLs. Keep relevant video previews linked to the video rather than the
   image viewer. Do not infer access to authenticated media from its URL.
5. DOCX packages can contain media outside `word/media`; resolve each image
   relationship to its actual package part rather than assuming a directory
   or filename. Compare versions and retain distinct instructional images,
   including those present only in an earlier Word source.

Verification must compare source text and link targets, including deliberately
renamed video labels, and account for any documented reordering. Check local
asset paths, image associations, valid nested-list structure, markers and
indentation. Test direct pages and the module shell at desktop and mobile
sizes, including mouse, keyboard and touch image expansion and video-preview
links. Check that CSS does not hide captions or notes following an image.
Record unverified external access and outstanding human instructional,
visual and accessibility review; automated comparisons are not a substitute.

## Recovering Gyazo images

For future tutorial and lecture conversions, use the local Gyazo backup at
`D:\Backups\Gyazo Backup` rather than depending on Gyazo:

1. Inventory Gyazo links and embedded images, and extract their image IDs.
2. Find matching files in the backup, including its ZIP archives if needed.
   Copy them into the target module repository's images folder, retaining their
   filenames. Verify the copies and do not overwrite a different existing file.
3. Compare each thumbnail with its linked recovered image visually and in
   context; matching an ID or a filename alone is not enough. When they match,
   keep the thumbnail and open the local full-size image rather than displaying
   a duplicate. If they differ, do not bind one as the other's enlargement:
   preserve both relevant images locally with clear source labels.
4. Comment out the corresponding original Gyazo links in the converted HTML for
   traceability; do not leave recovered images dependent on external Gyazo URLs.
   Preserve descriptive link text where it conveys instructional meaning.
5. If the full-size Gyazo original is missing, a verified matching Word-embedded
   image can supply local enlargement. Label its source, retain the original
   Gyazo reference and report the missing ID; do not claim that the Gyazo
   original was recovered. Retain distinct Word and published screenshots.
6. Verify copies and local paths, thumbnail display and image expansion,
   including within the module site shell. Review image descriptions and
   keyboard access.
