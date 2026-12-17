# The Coop

Home page for The Coop, served at https://thecoopbakery.com via GitHub Pages.

Orders are closed for the year. The page looks ahead to next year and lets someone leave an email or a phone number for a note when the porch reopens. It does not list items for sale or start an order.

Submitting that form does not place an order and does not send the address anywhere. This is a static site with no mail or text service. The page saves the address in this browser (`localStorage`, key `coopReopenNotice`) and shows a confirmation. If the browser blocks storage, the confirmation still appears and says it could not be saved.

The last menu still lives in `menu.json` for when the porch opens again.
