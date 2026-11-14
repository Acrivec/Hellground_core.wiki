# page_text

## Contents

- [entry](#entry)
- [text](#text)
- [next_page](#next_page)

[← Back to World database](Category_World_database "Category:World database")

This table holds the text for letter items or any items that when moused-over turn the cursor into a magnifying glass and on right-click will open up a window where you can read the contents of the letter.

| Field                   | Type                  | Null | Key | Default | Extra |
|-------------------------|-----------------------|------|-----|---------|-------|
| [entry](#entry)         | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [text](#text)           | longtext              |      | NO  |         |       |
| [next_page](#next_page) | mediumint(8) unsigned |      | NO  | 0       |       |

\`page_text\` table rev. 7933

#### <span id="entry">entry</span>

The ID of the text in the page. This number is unique to every text entry.

#### <span id="text">text</span>

The actual text. The message in this field will be shown as the text on a page.

#### <span id="next_page">next_page</span>

The ID of the next page's text [entry](#entry).
