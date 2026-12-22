# Photo Under X KB · ย่อรูปให้ไม่เกินขนาดที่กำหนด

A website wants a photo under 200 KB? Pick the limit, add your photos, and get the sharpest version that fits. The page is in Thai, with an English switch.

**Live:** https://thiraphat-ps-dev.github.io/photo-under-kb/

เว็บบอกว่ารูปต้องไม่เกิน 200 KB? เลือกขนาด ใส่รูป แล้วได้รูปที่ไม่เกินนั้น รูปอยู่ในเครื่องของคุณ ไม่ถูกอัปโหลด

One HTML file. No build step, no dependencies. A Content-Security-Policy in the page blocks network requests from its code.

## How it works

- **The limit is a hard limit.** 1 KB counts as 1,000 bytes, so the file passes whether a site counts 1,000 or 1,024.
- **Quality first, then size.** It looks for the highest JPEG quality (60 to 92%) that fits. Only when 60% is still too big does it reduce the width and height.
- **Photos that already fit are left alone.** A JPEG or PNG under the limit is given back unchanged, including its metadata. Shrunk photos are encoded again without EXIF data such as location.
- **Up to 20 photos at once**, saved one by one or as a ZIP, or shared straight to another app on phones that support it.

## Limits

- Shrunk photos are always JPEG. Transparent areas become white.
- Very small limits make small pictures; the page warns when text may be hard to read.
- HEIC photos open only in browsers that can decode them, such as Safari.
- Pictures above 16 megapixels are reduced to 16 megapixels when they need shrinking.

## How it was checked

In Chromium, with a 12-megapixel photo with EXIF rotation, random noise, a transparent PNG of text and a small JPEG, at limits of 5, 100, 200, 500 and 2,000 KB. All 20 saved files were within the limit and opened in Pillow, and the ZIP files passed Python's integrity test. Not tested on a physical phone, in Safari or in Firefox.

## License

MIT
