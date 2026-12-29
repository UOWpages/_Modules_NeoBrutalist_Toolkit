# Working milestone: AIMD pilot

Status: working pilot, not a released toolkit. Recorded 29 December 2026.

## Purpose and boundaries

The toolkit repository owns reusable guidance and, eventually, shared designs
and tools. Each module repository owns its teaching content, media, navigation
and published site. Keep tutorial and lecture systems separate. Do not replace
existing module pages during a pilot; add separately linked pages for review.

The pilot lives in the [AIMD repository](https://github.com/UOWpages/AIMD_Tutorial_Sheets_NeoBrutalist),
under `pilot-week-08/`, with links from its existing index. The current pilot
changes are local and unpublished. It contains a separate site shell, a Week 8
lecture and Week 08/09, 01, draft 02, 03 and combined 04/05 tutorial pages.

The design baseline is [3DIMD at commit `7426609322b7d842cc7741ac3dbb4e26c16f4d60`](https://github.com/UOWpages/3DIMD_Site/tree/7426609322b7d842cc7741ac3dbb4e26c16f4d60).
Read its [tutorial specification](https://github.com/UOWpages/3DIMD_Site/blob/7426609322b7d842cc7741ac3dbb4e26c16f4d60/docs/final-tutorial-template-spec.md),
[tutorial playbook](https://github.com/UOWpages/3DIMD_Site/blob/7426609322b7d842cc7741ac3dbb4e26c16f4d60/docs/tutorial-conversion-playbook.md),
[lecture specification](https://github.com/UOWpages/3DIMD_Site/blob/7426609322b7d842cc7741ac3dbb4e26c16f4d60/docs/final-lecture-template-spec.md),
and [lecture playbook](https://github.com/UOWpages/3DIMD_Site/blob/7426609322b7d842cc7741ac3dbb4e26c16f4d60/docs/lecture-conversion-playbook.md),
including their referenced templates and layout prompts, before converting.
Follow their applicable rules rather than treating this milestone as a
replacement for the specifications.

The pilot copies the reference site and slideshow CSS; its site JavaScript is
adapted for AIMD navigation, titles and recovered-image expansion. Small
pilot-specific styles handle source formatting and mobile layout. These copies
are not yet a packaged or versioned shared release.

## Conversion procedure

1. **Inventory and agree scope.** Identify the authoritative tutorial HTML,
   DOCX, PowerPoint, media and existing URLs; record versions, missing sources
   and uncertainties. Confirm the conversion target before editing.
2. **Preserve a baseline.** Keep source files unchanged, preserve any earlier
   reviewed conversion, and map source sections or slide numbers to output.
   Never regenerate over reviewed manual edits without an explicit review step.
3. **Convert the tutorial.** Follow the canonical tutorial page structure.
   Keep major tasks in top-level accordions and subtasks in their parent;
   preserve wording, order, lists and media placement. Use semantic ordered
   lists for numbered steps, lower-alpha details and lower-roman substeps,
   with equal indentation increments and compact spacing. Keep each image
   below its associated instruction. Group related material into nested
   accordions where appropriate, and use actual video titles while retaining
   their source URLs. Use the reference components for videos and pseudo-code,
   with valid nesting.
4. **Convert the lecture separately.** Map each source slide and its text,
   images, links and speaker notes to the lecture slideshow. Preserve required
   title, content, controls, counter and keyboard-hint regions. Keep the
   original slide rendering in a separate expandable section on every slide
   and retain access to the deck. Use yellow emphasis as a guide to conceptual
   groupings, not an automatic rule: use the 3DIMD `h3-detail` structure and
   indentation for headings and their supporting content. Use source text
   size, color, list markers and diagrams to identify hierarchy; keep numbered
   and bulleted groups together and preserve meaningful color distinctions.
   Keep source colors legible against the site background, and provide both
   structured text and the source diagram where that clarifies a slide. Do not
   turn every yellow instruction into a heading.
5. **Recover images.** Follow [Recovering Gyazo images](./reference.md#recovering-gyazo-images):
   search the specified backup by ID, copy verified matches into the module's
   images folder, comment out recovered Gyazo links, and use local images with
   thumbnail and expansion behaviour. Record unresolved IDs instead of silently
   dropping them.
6. **Review and verify.** Compare against sources and earlier conversions;
   validate text sequence, media, notes, links and local paths. Test navigation,
   accordions, image enlargement, lecture controls, mobile layouts and GitHub
   Pages-relative paths. Check accessibility and external media access, and
   record failures and unverified items. Automated checks supplement rather than
   replace human instructional and visual review.

## Pilot evidence and outstanding review

- The tutorial was converted from `Tutorial_08_09.htm`, alongside the source
  `Tutorial 08 09 Visual Scripting 01.htm` and DOCX. The selected lecture deck
  is `Docs/Lectures 2026 2027/Lecture Week 08 - VS and CW2 Design.pptx`. The
  request specified 2025–2026 as the latest material; confirm the directory
  year discrepancy before publication.
- The lecture pilot has 41 slides. Automated checks compared slide paragraph
  order, embedded image bytes, hyperlinks and speaker notes with the source
  deck, and checked that original slide renderings are present.
- Tutorial checks compared first-pass text, links and images and checked
  original tutorial image hashes, local paths and list nesting. Browser checks
  covered navigation, mobile layout and image expansion.
- Of 48 unique Gyazo IDs in the tutorial, 39 matched files in the backup and
  are used locally. Their original links are commented out; nine unresolved
  references remain. Existing matching thumbnails are retained, with local
  recovered images used for expansion.
- A complete instructional and visual review against the original tutorial
  document and all slide renderings remains outstanding. Some image
  descriptions are generic, and access to external Panopto and other media
  needs confirmation. Do not claim full visual or accessibility compliance
  until reviewed.

### Working milestone: lecture concept grouping

At this milestone the AIMD lecture used 54 `h3-detail` headings across 20 slides, guided by
yellow source emphasis and the 3DIMD styling. A scoped CSS adjustment preserves
deeper source indentation; the copied 3DIMD stylesheets remain unchanged. Each
slide retains its expandable original-slide reference.

Verification compared the ordered source text, ignoring formatting whitespace,
and preserved links, source images, notes and section names across all 41
slides. Browser checks covered lecture navigation, the original-slide view,
heading and indentation styles, and desktop and mobile layouts. Full
instructional and visual review remains outstanding.

### Working milestone: lecture hierarchy and source colors

The AIMD lecture pilot uses source text size, color and list markers to guide
concept grouping and indentation. It restores source list numbering and
nesting, including slide 19's multi-level OpenXR list, and keeps related
diagram text and images together on slides 26, 28, 30 and 32. Slide 26 uses
a crop of the original shape-based diagram; slide 30 also shows the related
graph from slide 31. Slide 29 retains its established layout. Source cyan,
green, blue and purple text colors are preserved, with contrasting backgrounds
where needed. Yellow source headings retain their emphasis without changing
the shared 3DIMD stylesheets. Each slide keeps its expandable original-slide
reference.

Checks compared all 41 slides with the prior pilot for instructional text,
links, images, speaker notes and original-slide references. Desktop and mobile
browser checks covered the revised lists, colors, diagrams, scrolling and
image enlargement. Instructional and visual review remains outstanding.

### Tutorial hierarchy refinement

The AIMD pilot's Tutorial 08/01 now groups the overview, free iPad model,
flattened-cube method, and screen/UI work into separate subsections.
Tutorials 08/01–08/03 use nested numbered, lettered and roman-numeral lists;
YouTube embeds use verified video titles. Images, links, embeds and source
comments were checked against the previous pilot. Desktop and mobile checks
confirmed equal list indentation and local image enlargement.

The source does not specify how to create the iPad screen material; the pilot
identifies that step as a suggestion rather than an original instruction.
The nine unresolved Gyazo references and the outstanding review above remain.

### Tutorial 01 pilot

Tutorial 01a and 01b are combined in a separately linked pilot page. The
published tutorial text is retained alongside relevant Word-source details;
the Word source also guides nested list hierarchy and restored highlights.
Three Gyazo screenshots were recovered from the backup. A fourth, whose
full-size Gyazo image was not found, is displayed from the Word document with
its original reference retained.

Checks covered source instruction text and links, video placement, local
assets, list nesting, desktop and mobile layouts, navigation, and image
expansion by mouse and keyboard. External video playback and a full human
instructional and accessibility review remain outstanding.

### Tutorial 03 pilot

Tutorials 03a–03c are combined in a separately linked pilot page. The 2025/26
Word sources guide the nested list hierarchy; an earlier 03b wording is
retained as a labelled source note. All 18 published-page images remain in
context. The 11 recovered Gyazo screenshots use local full-size images for
expansion, with the original links retained as comments.

Checks compared ordered source text, links and images and checked list
nesting, local assets, navigation, desktop and mobile layouts, and image
expansion by mouse, keyboard and touch. External media access and a full
human instructional and accessibility review remain outstanding.

### Tutorial 04/05 pilot

The combined pilot keeps the published instructions alongside differences from
both 2025/26 Word documents. Collider substeps follow their Word-source order;
the different published order is noted. Local images replace recovered Gyazo
references, with source links retained as comments. One published thumbnail
differs from its linked Gyazo image, so both versions are shown; an earlier
Word-only pointer-down graph is also retained. The full-size
Gyazo original for `2b34005e1ac917b6b6c0abc126692338` was not found; the
matching Word screenshot supplies local enlargement and its original link
remains available for reference.

Checks covered published text and Word-source differences, local assets, list
nesting, pilot navigation, desktop and mobile layouts, and mouse, keyboard and
touch image expansion. External media and instructional accessibility review
remain outstanding.

## Next milestone

Review the pilot with the module owner, resolve or explicitly accept outstanding
issues, and only then extract the reusable pieces needed by the pilot. Decide
how to package and pin shared releases after that review. The pilot conversion
helper was session-only; this repository does not yet provide a reusable
generator or an automatic regeneration workflow.
