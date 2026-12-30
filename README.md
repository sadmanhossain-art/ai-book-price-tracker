# AI Book Price Tracker (n8n)

Collects book prices from Rokomari, BoiBazar and Wafilife, analyzes them
with Gemini, saves a history in Google Sheets and emails a report.

![Workflow](workflow.png)

## Tools
n8n, JavaScript, Gemini, Google Sheets, Gmail

## Setup
1. Import `workflow.json` into n8n.
2. Connect your own Google Sheets, Gemini and Gmail credentials.
3. Create two tabs in a Google Sheet:

**Books:** book_title, author, publisher, marketplace, url,
regular_price, current_price, previous_price, active

**Price History:** checked_at, book_title, author, marketplace, url,
regular_price, current_price, previous_price, discount_percent,
change_percent, status, recommendation, summary, delivery_charge,
delivery_source, total_price, needs_review, review_reason,
page_publisher, page_edition, page_pages, page_isbn,
page_availability, edition_match, edition_note

4. Select your Sheet in all three Google Sheets nodes.
5. Set your email address in the Gmail node.

## Status
Delivery charges may be estimated or unknown.
The latest changes have not yet been tested end to end.
