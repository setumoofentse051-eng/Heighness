# Your Heighness website

Live at https://yourheighness.netlify.app

| Page | Who uses it |
|---|---|
| `index.html` | Members and visitors: the museum, joining the club, the Code of Conduct, membership cards and Highest in the Room |
| `frontdesk.html` | Reception: Front Desk password, clock-in, stock taking by barcode scanner, counter sales, orders, members |
| `management.html` | Lebo, Ofentse and Moshibudi: overview, Stock room with barcode labels, Sales, People, Action tracker, Minutes and the Finance Room |
| `minutes.html` | The Minute Book (also opens inside Management) |

All the pages share one Supabase database (the Minute Book's), so registrations, card orders,
members, stock, sales and clock-ins show on every device. Managers sign in with their
Minute Book email and password.

No build step: Netlify publishes this folder as it is.
