***Signal in the Noise - AI Equity Research Desk, India***

*Live links :*
Live Demo: https://illustrious-naiad-5ea910.netlify.app
GitHub: https://github.com/Aman-K-Sharma21/promptwaves

*Problem:* Fake rumours move prices faster than filings. Retail investors cannot tell signal from noise.

*What it does:*

5 anonymised companies, data frozen at Time T
Bull, Bear, Judge agents with debate log
Clickable citations with exact passage, no invented page numbers
Manipulation check for news vs rumour
3 market shocks: RBI hike, fake fraud, poisoned doc
Paper portfolio with 20% company cap and 30% sector cap
Explain Like I am 12 in English and Hindi
Calibration and backtest from company price history
Live Gemini rewrite is optional. If Gemini is busy, desk falls back to audited dataset thesis.

*How to run:*

Open index.html in any browser, or open the Live Demo link. No install, no backend, no build step.
Tech: Single HTML file, Tailwind CDN, vanilla JavaScript, Gemini Interactions API for optional rewrite.

*How to test in 60 seconds:*

Click A17, click one citation
Click RBI shock, switch to C11, check shock resets
Drag slider to 32%, check both caps turn red
Toggle Hindi

*Honest limits:*

Price history and filings are supplied dataset, not live market data
Brier Score 0.18 is desk level, accuracy is not scored because outcomes are sealed
No investment advice, paper trades only