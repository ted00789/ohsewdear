# OhSEWDear Website

Handmade creations for those dearest to you — custom kids’ clothes, hair accessories, home decorations, quilts, embroidery and more by Sarah Manas.

**Domain:** ohsewdear.com  
**Live on:** GitHub Pages (free)

---

## What’s included

- Home page with cheerful hero and category previews
- Gallery with category filters + “Request Similar” buttons
- Pricing page (placeholders ready for you to fill in)
- How It Works / FAQ
- Contact page with form that emails you + clickable phone + Instagram & Facebook links
- Soft pastel, playful & cheerful design
- Fully responsive (works great on phones and computers)
- Easy for all generations to navigate

---

## 1. Put the site on GitHub (free hosting)

1. Create a free GitHub account if you don’t have one: https://github.com
2. Create a **new repository** named something like `ohsewdear` (public is fine and free).
3. Upload all the files from this folder into the repository (you can drag & drop the whole folder on GitHub’s website).
4. Go to the repository → **Settings** → **Pages** (left sidebar).
5. Under “Source”, choose **Deploy from a branch** → Branch: `main` → Folder: `/ (root)` → Save.
6. After a minute or two, GitHub will give you a temporary address like `https://yourusername.github.io/ohsewdear/`.

---

## 2. Connect your Namecheap domain (ohsewdear.com) for free

1. In your GitHub repo → Settings → Pages, under “Custom domain” type: `ohsewdear.com` and save.  
   Also check the box for “Enforce HTTPS” once it becomes available.
2. GitHub will show you the DNS records you need (usually 4 A records + sometimes a CNAME).
3. Log into Namecheap → Domain List → Manage next to ohsewdear.com → Advanced DNS.
4. Delete any old A / CNAME records that conflict.
5. Add the records GitHub tells you (they look similar to this):

   | Type  | Host | Value                  | TTL  |
   |-------|------|------------------------|------|
   | A     | @    | 185.199.108.153        | Automatic |
   | A     | @    | 185.199.109.153        | Automatic |
   | A     | @    | 185.199.110.153        | Automatic |
   | A     | @    | 185.199.111.153        | Automatic |
   | CNAME | www  | yourusername.github.io | Automatic |

   (Use the exact IPs and CNAME that GitHub shows you — they can change slightly.)

6. Wait 5–60 minutes (sometimes up to a few hours). Your site will appear at https://ohsewdear.com.

---

## 3. Make the contact form email you (Formspree – free)

1. Go to https://formspree.io and sign up (free plan is enough).
2. Create a new form.
3. Copy the form endpoint (it looks like `https://formspree.io/f/xxxxxxxx`).
4. Open `contact.html` in a text editor.
5. Find this line:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
6. Replace `YOUR_FORM_ID` with your real Formspree ID.
7. Save, upload the updated file to GitHub, and the form will start sending messages to the email you registered with Formspree (you can set it to sewarren1999@gmail.com).

---

## 4. Add your logo

1. Put your logo file in the `images/` folder (recommended name: `logo.png`).
2. In every HTML file, change:
   ```html
   <img src="images/logo-placeholder.png" ...>
   ```
   to:
   ```html
   <img src="images/logo.png" alt="OhSEWDear logo">
   ```
   (You can also keep the text logo as backup.)

---

## 5. Add your real photos (20–50 is perfect)

1. Optimize the photos first (important for speed):
   - Resize so the longest side is about 1200–1600 pixels.
   - Compress them (free tools: https://tinypng.com or https://squoosh.app).
2. Put the optimized images in the `images/` folder.
3. Open `gallery.html`.
4. For each photo, copy one of the existing gallery-item blocks and change:
   - the `data-category` (kids-clothing, hair-accessories, home-decor, birthday, quilts, embroidery, small-items)
   - the image source and alt text
   - the title
   - the “Request Similar” link and data attribute

Example:
```html
<div class="gallery-item" data-category="hair-accessories">
  <div class="img-wrap">
    <img src="images/bow-set-pink.jpg" alt="Pink hair bow set">
  </div>
  <div class="info">
    <h3>Pink Bow Set</h3>
    <p class="category">Hair Accessories</p>
    <a href="contact.html?item=Pink%20Bow%20Set" class="btn btn-pink" data-request-item="Pink Bow Set">Request Similar</a>
  </div>
</div>
```

---

## 6. Fill in the prices

Open `pricing.html` and replace every `$X` with your real starting prices.

---

## Need help later?

You can come back to this chat anytime with questions about adding photos, changing colors, updating text, or anything else.

Enjoy your new site!  
— Built for OhSEWDear 💕