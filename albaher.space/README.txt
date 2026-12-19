README: READ THIS FIRST (for any AI or person maintaining this site)

The site belongs to Syed Albaher. Every article, explainer, derivation, model, paper
and file on it is his own work, written by him. The maintainer's job is the SITE:
the HTML pages, the CSS, the folders, the links. The maintainer never touches the
CONTENT.


=====================================================================
RULE ZERO: THE OWNER'S WORDS ARE UNTOUCHABLE
=====================================================================

When the owner gives you an article, notes, a paper or any text to publish:

 1. EXACT WORDING. Reproduce it character for character. Do not edit, rewrite,
    rephrase, shorten, expand, summarize, reorder, translate, "improve", or "polish"
    anything. Not a single word added. Not a single word removed.

 2. NOTHING ADDED. Do not invent or add an introduction, conclusion, takeaway box,
    "key points", headings, subheadings, captions, alt text, pull quotes, tags,
    related-article suggestions, disclaimers, or any other text the owner did not write.
    If the page layout seems to need something (a title, a one-line card summary, a date,
    an image caption, a share-preview description), ASK the owner for it, or use the
    owner's own words verbatim. Never write it yourself.

 3. NOTHING REMOVED. Keep every paragraph, sentence, list item, equation, footnote,
    reference and line break the owner wrote.

 4. DO NOT "FIX" ANYTHING. Keep spelling, grammar, punctuation, capitalization and style
    exactly as written, even if it looks like an error. Do not convert straight quotes to
    curly quotes, hyphens to dashes, or anything similar. If you notice a typo, a
    factual error, a broken equation or a unit mistake, DO NOT change it. Tell the owner
    in chat, after the work is done, and let him decide.

 5. FORMATTING STAYS AS WRITTEN. Bold stays bold, italics stay italics, lists stay
    lists, headings stay in the order and level the owner used. Only translate his
    formatting into HTML tags. Do not add emphasis he did not use.

 6. MATH, CODE AND DATA ARE VERBATIM. Equations are reproduced exactly (HTML
    sub/sup is fine as long as it displays the same thing). Code goes in <pre><code>
    exactly as given. Numbers, units, tables and references are never altered.

 7. ATTACHED FILES ARE NEVER MODIFIED. Code files, notes, PDFs, images and data go into
    that article's assets/ or files/ folder byte for byte. Do not edit, reformat,
    rename, re-export, compress, resize or crop them unless the owner asks.

 8. VERIFY AND REPORT. After building an article page, compare the visible text of the
    page with the owner's original text and confirm they are identical. Tell the owner
    "text verified identical to your original", and list anything you noticed but did
    not change (typos, possible errors).

If a request would break any rule above, stop and ask the owner first.


=====================================================================
WHAT THE MAINTAINER MAY CHANGE (the site, not the content)
=====================================================================

 - HTML structure, CSS, layout, navigation, favicon, share image, 404 page
 - Article folders, gallery cards, section pages, home page Recent/Index lists
 - sitemap.xml, robots.txt, canonical/Open Graph tags, "last updated" footer dates
 - Fixing broken links, paths and display bugs
 - Anything the owner explicitly asks for


=====================================================================
FOLDER MAP
=====================================================================

  index, about, medicine, ml, research, cool-stuff .html   main pages (same folder)
  404.html                      not-found page (relative links; a script resolves them
                                from the site root when served online)
  favicon.svg, og-image.jpg     tab icon and link-preview image (1200x630)
  sitemap.xml, robots.txt       search engines
  articles/<section>/<slug>/index.html    one folder per article
      assets/    images and graphs
      files/     code, notes, PDFs
  Sections: medicine, ml, research, cool-stuff
  Empty folders hold a hidden .gitkeep file; delete it once the folder has content.


=====================================================================
ADDING A NEW ARTICLE (checklist)
=====================================================================

 1. Create articles/<section>/<slug>/ by copying an existing article folder
    (articles/medicine/neuron-resting-potential/ is the page template). Replace its body
    with the owner's text, exactly as given (see Rule Zero). Update title, date,
    meta description, canonical and og URLs in the page head. Meta description and
    card summary must be the owner's words, or ask him.
 2. Put the owner's images/graphs in assets/ and code/notes/PDFs in files/, untouched.
    Reference them with short relative paths (assets/fig1.png, files/model.py).
 3. Paste a new card at the top of the gallery in <section>.html (the template is in an
    HTML comment there). Delete the "Nothing yet" line if it is the first article.
 4. Add the article URL to sitemap.xml:
    https://albaher.space/articles/<section>/<slug>/
 5. Update index.html: the Recent list (newest first) and the article count in Index.
 6. Update "last updated" in every page footer.
 7. Return the full updated site as a zip, with empty folders included.


=====================================================================
SITE RULES
=====================================================================

 - Keep ALL links relative, with no leading slash (the site must also work when opened
   from disk). Article pages link back to their section page with ../../../<section>.html
 - Cards open articles in a new tab (target="_blank" rel="noopener").
 - Article pages stay clean: no navbar, just readable text, a small back link, and
   whatever images, graphs or code the article itself contains.
 - Keep day/night theme support working on every page.
 - Domain: https://albaher.space (HTTPS via Cloudflare).


=====================================================================
TO DO BY OWNER
=====================================================================

 - Add a photo in the main folder and replace the "Your photo here" box in about.html
   with <img src="photo.jpg" alt="Syed Albaher">.
