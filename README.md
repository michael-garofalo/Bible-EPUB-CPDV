# The Sacred Bible — CPDV EPUB
The Catholic Public Domain Version (CPDV) of the Sacred Bible as a digital book (EPUB)

* [The-Sacred-Bible-CPDV.epub](https://github.com/michael-garofalo/Bible-EPUB-CPDV/releases/download/v2.0.0/The-Sacred-Bible-CPDV.epub)

## History

On March 28th, 2009, Ronald L. Conte Jr. completed a translation of the Sacred Bible, from the Latin Vulgate using the Douay-Rheims as a guide. This translation was then placed into the public domain. That is why this version of the Bible is known as the CPDV — Catholic Public Domain Version.

* https://www.sacredbible.org
* https://www.sacredbible.org/catholic/index.htm

An EPUB version of CPDV was published on the official CPDV website. The metadata contained within that EPUB states that the publish date is November 2010.

## Why A New Version?

This project is about technologically modernizing the EPUB. A lot has changed regarding digital book readers and EPUB standards. The updated EPUB addresses several problems.

* Errata — This is the main motivation for the project. On the https://www.sacredbible.org/errata.htm webpage it lists corrections in the translation.

> February 26 of 2025 -- corrections to the CPDV
> 
> Philippians 3:1 - "it is not necessary" corrected to "it is necessary".

That was the catalyst for considering other improvements, as the original EPUB lacks modern features.

## Technological Improvements

* **Accessibility** — The EPUB passed an [Ace By DAISY](https://github.com/daisy/ace-gui) check, with no violations
* **EPUBCheck** — The EPUB passed an EPUBCheck using the epubcheck-standalone software. ([epubcheck-standalone](https://github.com/jlarmstrongiv/epubcheck-standalone))
* **Modern EPUB 3 Formatting** — The EPUB was upgraded to EPUB 3, with fallbacks for EPUB 2.
* **Improved Table of Contents** — On EPUB readers that support a collapsible Table of Contents, navigation can be more intuitive. In one spot, a Book can be selected, and then the chapter can be selected.
* **New Styling** — Using modern CSS, while being mindful of older devices, the new page layout has better spacing and clearer separation of verses, in order to enhance readability.
* **Reduced File Size** — The HTML was designed to be lightweight and optimized. The newer EPUB is takes up slightly less storage space than the original.


## Limited Text Changes

Since this update is mainly technologically focused, the intention was to preserve the original translation of the CPDV. However, this updated version of the CPDV differs from the original with the titles used for certain books. As an example, _“The Song of Solomon (Canticle of Canticles)”_ was the original text, and it was changed to _“The Song of Songs (The Song of Solomon)”_ in this updated version. The main header is consistent with the traditional Latin, while the subhead is in parentheses. That second part contains the name that might be more familiar to other Christian denominations.

That usage of parentheses is consistent with the numbering in the book of Psalms. In Catholic tradition, the numbering can be different from other versions of the Bible. This version of the Bible is inviting to all Christians, as the numbers within the parentheses contain the alternate numbering. That is how the matter was managed in the original CPDV EPUB.

The title changes in the updated CPDV reflect that logic. It's a Catholic version of the Bible, therefore the naming and numbering should follow Catholic tradition. But for someone new to the faith, they might be confused if they see a different number for a quoted verse in Psalms. By including the information for both, this version of the Bible can be more useful to more people.


## EPUB Readers

* **Apple Books** — https://apps.apple.com/us/app/apple-books/id364709193
* **Calibre** — https://calibre-ebook.com/download / https://github.com/kovidgoyal/calibre
