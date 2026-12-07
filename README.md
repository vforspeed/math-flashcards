# 🧮 Math Flash Cards

A simple, kid-friendly flash card game for practising addition, subtraction, multiplication and division. It is one HTML file with no build step and no dependencies.

## Features
- Pick any mix of **+ − × ÷**
- 3 levels:
  - **Easy:** numbers up to 10, tables up to 5
  - **Medium:** numbers up to 50, tables up to 12
  - **Hard:** numbers up to 100, tables up to 15
- Rounds of 10, 20 or 30 cards
- A card flip shows the right answer after each try
- Score, streak counter, and a best streak saved in the browser
- **Practise missed cards** replays only the cards you got wrong
- No negative answers and no decimals: division always comes out whole

## Put it on GitHub Pages
1. Create a new public repository on GitHub, for example `math-flashcards`.
2. Upload `index.html` and `README.md`: **Add file → Upload files → Commit**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, and folder to **/ (root)**. Then click **Save**.
5. Wait about a minute. Your site will be live at:
   `https://<your-username>.github.io/math-flashcards/`

## Customise
- Number ranges are set in `RANGES` near the top of the `<script>` section.
- Colours are set in `:root` at the top of the `<style>` section.
