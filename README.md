# Trips Tracker — مصاريف الكشتات

A one-page app for splitting group trip expenses. Add the people on the trip, record who paid for fuel, firewood, food and other costs, and the app shows each person's balance and the fewest transfers that settle who pays whom.

تطبيق بصفحة وحدة لتقسيم مصاريف الطلعات: تضيف الجماعة، تسجل منو دفع البنزين والحطب والأكل، وبالنهاية يطلعلك منو يدفع لمنو وكم.

## Features

- Trips with members; rename or remove people
- Expenses by category: fuel, firewood, food, drinks, booking, other
- Uneven splits: a default share per person (×0.5, ×2, ×3…), per-expense shares, or exact amounts
- Balances, spending by category, and settlement with the fewest transfers
- Settlement rounding to the nearest 250 IQD (optional)
- "Paid" button to record a settlement transfer
- Copy the result or send it to WhatsApp
- Dashboard with spending ring, your status and quick stats; 3D icons and buttons; foldable sections
- 3D icons from Microsoft Fluent Emoji (MIT, see icons/LICENSE.txt); bottom toolbar with edit, add expense and share
- Online (Claude) version: each trip is private to its group, shared by an invite link; trip manager and member roles, "added by" on each expense, change the invite link, remove a member; people without edit access who open a trip link see that trip in view-only mode

## Use it

Open `index.html` in any browser, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

When opened from GitHub Pages or as a file, data is saved in that browser only (localStorage), so each phone keeps its own trips. The shared version, where the whole group adds expenses to the same trip and each trip is private to its group, runs as a Claude artifact. Invite links and roles only work there.
