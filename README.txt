FIDJI LAPIOS — WEBSITE
======================

Files
-----
index.html   Home page (one full-screen image)
works.html   Works page (two columns; click a work to open the slideshow)
exhibitions.html   Exhibitions page (two-column grid)
exhibitions/       One page per exhibition (See Through, Turps, The Never
                   Ending Story), plus _template.html for new ones
about.html   About page (bio)
cv.html      CV page (exhibitions, publications, education)
style.css    Colours, fonts and layout for every page
images/      Put your image files here

To preview: double-click index.html to open it in your browser.


Updating the site
-----------------
Open a page in any text editor (TextEdit on Mac in plain-text mode,
Notepad on Windows, or the free VS Code). Each page has a comment
starting with "TO ADD" or "TO UPDATE" that shows what to copy.

New work:   in works.html copy a <figure> ... </figure> block,
            paste it at the top, change the text, and set the image
            to  src="images/your-file.jpg"  (file goes in images/).
New show:   in cv.html copy an <li> ... </li> line and edit it.
New exhibition page:
            1. Copy exhibitions/_template.html, rename it (e.g.
               exhibitions/see-through.html) and fill in the title,
               details, text and photos. On these pages, images are
               written as  src="../images/your-file.jpg"
            2. In exhibitions.html copy a <figure> block, paste it at
               the top, and point its link at your new page.
Home page:  in index.html change the src of the image (look for
            "TO CHANGE THE HOME IMAGE").

Tip: resize photos to about 2000px on the longest side before
adding them, so the site stays fast.


Putting it online for free (Netlify, easiest)
--------------------------------------------
1. Go to https://app.netlify.com/drop and make a free account.
2. Drag this whole folder onto the page. You get a live link at once.
3. To update later: open your site in Netlify > Deploys, and drag
   the updated folder onto it again.
4. Your domain: Site configuration > Domain management > Add a domain,
   then follow Netlify's instructions to point fidjilapios.com at it.

Cloudflare Pages (dash.cloudflare.com > Workers & Pages > Create >
Pages > Upload assets) works the same way.


Leaving Squarespace safely
--------------------------
1. Put the new site online and check it on your phone and computer.
2. Point (or transfer) fidjilapios.com to the new host.
3. Make sure every image is in the images/ folder (not loading from
   squarespace-cdn.com) before you cancel the Squarespace plan.
4. Then cancel the Squarespace website subscription.
