# Hardware Portfolio

Simple one-page HTML/CSS portfolio site for U.S. hardware engineering job applications. It includes separate resume buttons for ASIC verification/RTL roles and FPGA/digital hardware roles.

## File Structure

```text
hardware-portfolio/
|-- index.html
|-- styles.css
|-- README.md
`-- assets/
    |-- ARNAV_VERIFICATION.pdf
    `-- ARNAV_FPGA_RESUME.pdf
```

## Add or Replace Resume PDFs

1. Open the `assets/` folder.
2. Replace the existing PDFs with the updated versions.
3. Keep the filenames exactly the same:
   `assets/ARNAV_VERIFICATION.pdf`
   `assets/ARNAV_FPGA_RESUME.pdf`
4. If you change the filenames, update the resume links in `index.html`.

## Test Locally

Open `index.html` directly in a browser.

You can double-click the file or right-click it and choose your preferred browser. Because the site uses plain HTML and CSS only, no build step or local server is required.

## Push to GitHub

Run these commands from the `hardware-portfolio/` folder:

```bash
git init
git add .
git commit -m "Initial portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Enable GitHub Pages

Go to GitHub repository -> Settings -> Pages -> Deploy from branch -> main -> root.

After GitHub finishes deploying, your site should be available at:

```text
https://YOUR_USERNAME.github.io/
```

## Testing Checklist

- ASIC Verification resume opens correctly
- FPGA resume opens correctly
- GitHub link works
- LinkedIn link works
- HDLBits link works
- Email link opens mail client
- Project GitHub links work
- Website looks good on mobile
- Website loads correctly from GitHub Pages
- PDF filenames match exactly:
  `assets/ARNAV_VERIFICATION.pdf`
  `assets/ARNAV_FPGA_RESUME.pdf`
