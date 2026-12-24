# Apni Website ko Google Search me Kaise Layein (Simple Guide)

Sirf HTML file computer/phone me rakhne se site Google par nahi aati. Google par dikhane ke liye ye 4 steps follow karein:

## Step 1: Site ko Internet par Live (Host) karein
Is folder ki saari files (`index.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`) ek saath free hosting par upload karein:
- **Option A (Sabse Aasaan):** [Netlify Drop](https://app.netlify.com/drop) — poora folder drag-and-drop kar dein. Aapko turant `https://yourname.netlify.app` link mil jayega.
- **Option B:** **GitHub Pages** ya **Vercel** (free & fast).
- **Option C (Apna Domain):** Hostinger / GoDaddy / Namecheap par apna `.com` ya `.in` domain buy karke `public_html` me ye files upload karein.

## Step 2: Domain URL Update karein
Jab aapki site live ho jaye aur aapko asli URL mil jaye (jaise `https://kartiksoni01221997-boop.github.io/sarkari-updates/`), to:
1. `index.html` me jahan-jahan `https://kartiksoni01221997-boop.github.io/sarkari-updates/` likha hai, usko apni asli URL se replace kar dein.
2. Footer me **Admin Mode → Site Settings** kholkar **Live Website URL** daalein aur **Download sitemap.xml** + **Download robots.txt** karke un dono files ko bhi hosting par upload (replace) kar dein.
3. Sample `https://example.com` links aur `Sample Entry:` text ko asli official links & details se replace karein.

## Step 3: Google Search Console me Add & Verify karein
1. [Google Search Console](https://search.google.com/search-console) open karein aur Gmail se login karein.
2. **Add Property** → **URL Prefix** me apna live URL (`https://...`) daalein.
3. Verification ke liye **HTML tag** option chunein, aur us `<meta name="google-site-verification" ... />` tag ko `index.html` ke `<head>` me paste karein (jahan comment diya hua hai), phir file dubara upload karke **Verify** click karein.

## Step 4: Sitemap Submit & Indexing Request karein
1. Search Console ke left menu me **Sitemaps** par jayein.
2. `sitemap.xml` likhkar **Submit** karein.
3. Upar **URL Inspection** box me apna homepage URL daalein aur **Request Indexing** click karein.

## Important Baatein
- Google par aane me aam taur par **2 se 14 din** lagte hain (pehle `site:yourdomain.com` search karke check karein).
- Abhi **Admin Mode** me jo bhi posts aap edit/add karte hain, wo sirf **aapke apne browser (`localStorage`)** me save hote hain. Sabhi visitors aur Google ko nayi jobs dikhane ke liye posts ko `index.html` me update karna ya aage **Firebase / Supabase / backend database** jodna zaroori hoga.
