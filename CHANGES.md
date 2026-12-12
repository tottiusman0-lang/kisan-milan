# Farmer / buyer friendliness update

- Voice guide: one big floating "Listen" button on every screen (page is read once automatically, Listen replays it). Now covers ALL screens in English, Hindi and Telugu, including loans, help, history, buyer payments, buyer history, make-offer and payment summary.
- New buyer Payments page; farmer "Money you will receive" section; real payment summary screen.
- Farmer and buyer dashboards show real data (orders, offers, crops available) instead of fixed sample numbers.
- Loans and Schemes: national schemes (KCC, PM-Kisan, PMFBY, AIF) with plain descriptions and official links.
- Help: free Kisan Call Centre number (1800-180-1551) and problem report that saves to the backend.
- Removed: developer and demo lines, fake sample listings, fake vehicle/route data, non-working Google sign-in button, dead filter chips.
- Kept: all notifications (crop listed, new offer from buyer, offer sent, order created); new offers are also read aloud.
- Note: old versions of some functions remain earlier in index.html; the newer ones in the "v2" block near the end replace them.

## Update: OTP login + voice stop fix
- Phone number + 6-digit OTP login (default). Email/password still available via "Use email and password instead".
- OTP codes are hashed, expire in 5 minutes, allow 5 wrong tries, 30 s between sends, 5 sends per hour.
- OTP_MODE=demo (default): no SMS is sent; the code is printed in the terminal and shown on screen. OTP_MODE=twilio / msg91 send real SMS (need your own account, keys and internet; not tested here).
- Voice guide now speaks in short sentences and is cancelled on every page change, when the page is hidden/closed, and when Stop is tapped. index.html is sent with no-cache so a refresh always loads the newest version.
