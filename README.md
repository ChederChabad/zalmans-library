# Zalman's Library

The website of Zalman's Library at Shmuel Zahavy Cheder Chabad, 148 Thornridge Drive, Thornhill, Ontario.

The library is dedicated in memory of Zalman Borenstein OBM, a 4th-grade student at the Cheder.

## What is here

This repository holds the library's public website: the About page, the Expansion Campaign 5787, the wish list of books to sponsor, the list of books already on our shelves, membership, and the form to suggest or give a book.

The site is hosted free by GitHub Pages. The donation total and the list of sponsors are read live from a public Google Sheet, so new gifts show up on the site without anyone editing these files.

## Contact

Shmuel Zahavy Cheder Chabad
148 Thornridge Drive, Thornhill, Ontario L4J 1E3
905-764-8721
office@chederchabad.com

Donations by eTransfer: payments@chederchabad.com. Every gift, of any amount, gets an official tax receipt from Shmuel Zahavy Cheder Chabad.

## How the files are organized

- `index.html` is the page itself. It is small and loads the rest.
- Large files (the program, the book data, the book covers and the photos) are stored in pieces of under 60 KB inside the `parts` folder, so they can be updated one small piece at a time. The page puts the pieces back together when it loads.
- Nothing private is stored here: no donor records, no family information, and no passwords.

## Updating

Changes are made by Claude on behalf of the school and pushed here directly. If you edit a file by hand, note that the pieces in `parts` are generated, so editing one piece alone can break the page.

## Privacy and safety

- This repository is public so that GitHub can host the site for free. Everything in it is already shown on the public website.
- Donor names appear on the site only when the donor gave permission; anyone who asks to stay anonymous is listed as "Anonymous".
- The school's SchoolSet account, payment processor and family records are not connected to this repository in any way.
- Access to this account is limited to the school's own login and the Claude connector the school approved, which the school can remove at any time under Settings, Applications.
