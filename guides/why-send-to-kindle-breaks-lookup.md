# Why Send-to-Kindle Breaks Custom Dictionary Lookup

One of the most common mistakes when installing a custom Kindle dictionary is sending the `.mobi` file via **Amazon's Send to Kindle** (email or web uploader).

## What Happens When You Use Send to Kindle
1. Amazon's cloud servers re-process uploaded files into KFX / personal document format (`PDOC`) so they sync across devices.
2. During that conversion, Amazon **strips out the special MOBI dictionary index metadata** (`DictionaryInLanguage`, `DictionaryOutLanguage`, `<idx:orth>`, and `<idx:iform>` inflection tables).
3. As a result, the file shows up in your Kindle Library like a regular e-book instead of appearing in your tap-to-lookup dictionary menu.

## The Fix
Always copy the `.mobi` file directly over USB into your Kindle's `documents/dictionaries/` folder:
- Preserves the full `<idx:orth>` and `<idx:iform>` inflection index.
- Keeps lookups 100% instant and offline.
- Works on all physical Kindles, including 2024+ 12th Gen / Colorsoft / Scribe models (using Windows File Explorer or free **OpenMTP** on macOS).

See the step-by-step instructions: [Kindle USB & OpenMTP Installation Guide](kindle-usb-installation.md).
