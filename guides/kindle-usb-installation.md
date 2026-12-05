# How to Install Custom Dictionaries on Amazon Kindle (USB & 2024+ MTP)

Installing a custom `.mobi` lookup dictionary on any physical Kindle e-reader takes less than 2 minutes.

> **Do NOT use Send to Kindle (email or web upload):** Amazon's Send-to-Kindle service converts files into regular e-books and strips out the dictionary lookup index. Always copy the `.mobi` file over USB. See [Why Send-to-Kindle Breaks Dictionary Lookup](why-send-to-kindle-breaks-lookup.md).

---

## Step 1: Unzip Your Download
Extract the `.zip` archive on your computer so you have the `.mobi` file (for example, `Crolinga_Hungarian_English_Kindle_Dictionary.mobi`).

---

## Step 2: Connect Your Kindle via USB

### Windows (All Kindle Models, including 2024+ 12th Gen / Colorsoft / Scribe)
1. Connect your Kindle to your PC with a **data-capable USB cable** (some cheap charging cables do not transfer data).
2. Open **File Explorer** → click your **Kindle** device → **Internal Storage** (on 2024+ MTP models) → open `documents/dictionaries/`.
   - *If the `dictionaries` folder does not exist inside `documents`, create it.*
3. Copy the `.mobi` file directly into `documents/dictionaries/`.
4. Safely eject and unplug your Kindle.

### macOS — Older Kindles (2022 and earlier)
1. Connect your Kindle via USB; it mounts in **Finder** as a regular external drive named `Kindle`.
2. Open `Kindle` → `documents` → `dictionaries/`.
3. Drag and drop the `.mobi` file into `documents/dictionaries/`.
4. Eject `Kindle` in Finder before unplugging.

### macOS — 2024+ Kindles (12th Gen Paperwhite, Basic 2024, Colorsoft, Scribe)
Newer Kindles use **MTP (Media Transfer Protocol)** instead of USB Mass Storage, so macOS Finder does not show them natively.
1. Install the free, open-source **[OpenMTP](https://openmtp.ganeshrvel.com/)** app (or Amazon's Send to Kindle USB File Manager).
2. Close any apps that hijack MTP (like Google Drive, Android File Transfer, or Calibre) and plug in your Kindle.
3. In OpenMTP's right-hand pane, open `documents/dictionaries/`.
4. Drag the `.mobi` file from your Mac into `documents/dictionaries/`, then unplug.

---

## Step 3: Activate the Dictionary on Your Kindle

1. Wait ~30 seconds after unplugging so Kindle indexes the new dictionary.
2. Open any book in that language and **tap and hold** a word.
3. At the bottom-right of the popup card, tap the current dictionary name and choose your **Crolinga** dictionary.
4. *(Optional)* To set it as the permanent default for that language, go to **Settings → Language & Dictionaries → Dictionaries**, select the language, and choose your custom dictionary.

---

## Troubleshooting

- **Dictionary appears in my Library as a regular book, not in the lookup popup:** Make sure the `.mobi` file was copied over USB into `documents/dictionaries/` (not emailed via Send to Kindle) and restart your Kindle (**Settings → Device Options → Restart**).
- **Kindle doesn't show up on computer:** Try a different USB cable (many cables are charge-only) and plug directly into the computer rather than an unpowered USB hub.
- **Wrong language metadata in the book:** Kindle selects the default dictionary based on the e-book's declared language tag. If a book is mis-tagged (e.g., a Polish book tagged as English), tap the dictionary name at the bottom of the popup card to switch manually.

Full catalog & live browser preview: **[crolinga.com](https://crolinga.com)**
