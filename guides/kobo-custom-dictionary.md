# How to Install Custom Dictionaries on Kobo (`dicthtml`)

Kobo e-readers natively support custom offline dictionaries in `dicthtml-*.zip` format—no jailbreak or third-party firmware required.

---

## Step 1: Connect Your Kobo via USB
1. Plug your Kobo e-reader into your Windows PC or Mac using a data-capable USB cable.
2. Tap **Connect** on your Kobo's screen.
3. Open the `KOBOeReader` drive in File Explorer (Windows) or Finder (macOS).

---

## Step 2: Show Hidden Folders (`.kobo`)
Kobo stores system and dictionary files inside a hidden `.kobo` folder at the root of the drive:
- **macOS:** Press `Cmd + Shift + .` (period) in Finder to reveal hidden folders.
- **Windows:** In File Explorer, click **View → Show → Hidden items**.

---

## Step 3: Copy the Dictionary into `.kobo/custom-dict/`
1. Open `.kobo/` → open `custom-dict/` (if `custom-dict` does not exist yet, create a new folder named `custom-dict` inside `.kobo/`).
2. Copy the `dicthtml-*.zip` file **as a `.zip` file** (do **not** unzip it!) into `.kobo/custom-dict/`.
   - Example filename: `dicthtml-pl-en.zip` or `dicthtml-hu-en.zip`.
3. Safely eject `KOBOeReader` and unplug the USB cable.

---

## Step 4: Use the Dictionary While Reading
1. Open any book on your Kobo and **press and hold** a word.
2. Tap the dictionary selector dropdown at the bottom of the definition popup and choose your newly installed dictionary.
3. Kobo remembers your chosen dictionary automatically as you read.

---

## Troubleshooting
- **Dictionary doesn't appear in the dropdown:**
  - Confirm you did **not** unzip the `.zip` file.
  - Confirm the folder is named `.kobo/custom-dict/` (all lowercase, with the hyphen).
  - Reboot your Kobo once after ejecting.

Full catalog & live preview: **[crolinga.com](https://crolinga.com)**
