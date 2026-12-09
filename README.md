# Discoverability and Metadata Starter

Use this small site for Module 6 practice if you do not want to use your capstone yet.

## Files

- `index.html`: sample page with intentionally weak metadata and link text.
- `styles.css`: simple styling so the page can be inspected in a browser.
- `garden-workshop.svg`: sample image asset.

## Practice goal

Improve:

- page title - I changed the page title from "Home" to "Garden Skills Workshop," because that is the H1 of the website.
    Evidence: According to this (https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/title) MDN Article, "In general, a longer, descriptive title performs better than short or generic titles." Garden Skills Workshop is a more specific title than "home," because many websites have a home page.

- meta description - Added a new meta description. Because the first line of the site is, "Join a one-day community workshop on container gardening, accessible paths, desert shade, and seasonal maintenance," I used this structure to craft a description that highlighted the workshop, the information available on the website, and the registration feature.
    Evidence: According to this (https://developers.google.com/search/docs/appearance/snippet) Google Search Central Article, meta descriptions should summarize the content on the page. My meta description follows the format of the examples listed on the page.

- crawlable/descriptive links - I changed link names to be more descriptive. For example, I changed one link from saying "Click Here" to say "Home," because it is intended to guide users back to the home page. I also made sure that all of the links were specific. Instead of just linking to a section, I specified the page as well.
    Evidence: According to this (https://developers.google.com/search/docs/crawling-indexing/links-crawlable) Google Search Central Article, best practices for links include resolving into an actual web link. If this was a full site, I would link pages, not just sections.
- canonical decision - I added a canonical URL based on the published GitHub site.
    Evidence: According to this (https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) Google Search Central Article on canonicalization, one of the reasons for including a canonical URL is "To consolidate signals for similar or duplicate pages." This is important for this page, because the name of this page is very generic.

- image filename/context/alt decision - I changed the image's alt text to be more descriptive. According to this (https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img#alt) MDN article, alt text is important because it, "Defines text that can replace the image in the page," in case the image cannot load, or in case a user is using a screen reader. Previously, the text just said "an image," but that wasn't descriptive enough so I changed it to explain what the image represented.

- social preview metadata - I added metadata built around the title and description I created. According to this (https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata) MDN article, "Many of the features you'll see on websites are proprietary creations designed to provide certain sites (such as social networking sites) with specific information they can use." This includes information such as the page title and type. I followed the formatting recommended by the Open Graph Protocol to ensure that I had the basic forms of metadata required for a site to be easy to search.

- structured-data decision - I chose not to include structured data on this page. I did not feel that the content on this page fit into any of the structured data categories provided by Google Search Central. I  was tempted to use image, but the image on this site is not the focus of it. (https://developers.google.com/search/docs/appearance/structured-data/search-gallery)

- ranking-claim limits - An unsupported ranking claim about this site would be, "This website will appear in the top 5 results." Not only is the content of this website generic, the site also contains no rich results, meaning it will likely not be highly ranked.

- I checked the page source, and the metadata was in the document head.

## AI Disclosure
I did not use AI to complete this assignment.

