# FoodWiz: Download Page

The landing and download page for **FoodWiz**, an Android app for tracking your campus FoodPark balance and orders.

**Live site:** [joelak07.github.io/FoodWizApp](https://joelak07.github.io/FoodWizApp/)
**App source code:** [joelak07/FoodWiz](https://github.com/joelak07/FoodWiz)

<p align="center">
  <img src="sc1.jpg" width="220" alt="Screenshot 1" />
  <img src="sc2.jpg" width="220" alt="Screenshot 2" />
  <img src="sc3.jpg" width="220" alt="Screenshot 3" />
</p>

## What's on the page

- App icon, version number and download size
- **Download** button for the latest APK
- Screenshot gallery that opens full size in a modal
- "What's new" release notes
- An app description with a "Read more" toggle

## Tech Stack

Plain **HTML, CSS and JavaScript**, with no build step. It uses Google Fonts (Poppins) and Font Awesome, and is hosted on **GitHub Pages**.

## Run locally

```bash
git clone https://github.com/joelak07/FoodWizApp.git
cd FoodWizApp
# open index.html in your browser, or serve it:
npx serve .
```

## Releasing a new version

1. Upload the new APK and update the **Download** link in `index.html`.
2. Update the version number, size and "What's new" section.
3. Push to `main`. GitHub Pages redeploys automatically.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Page markup |
| `styles.css` | Styling |
| `script.js` | Screenshot modal and "Read more" toggle |
| `sc1.jpg` – `sc3.jpg` | App screenshots |
| `FoodWiz.png`, `favicon.ico` | Icons |
