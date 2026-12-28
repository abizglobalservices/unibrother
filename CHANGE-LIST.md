# Change List, Round 4 Optimization, Date 2026-12-28

Site: unibrother, Unibrothers Private Limited
Branch: changes/2026-12-28-optimize
Sardar ka hukm: website ko optimize karo specially video ko without losing quality.
Scope lock: video encode, images recompress/resize, duplicate CSS, font woff2, lazy/priority attributes, Products 320 overflow 2px, stamp ?v=4. Code/layout/animation/text same, quality kharab nahi.
Baseline: tracked total 61,472,355 bytes, video 21,136,178 bytes 1920x1080 30fps 65.92s muted autoplay hero, Home weight 30,287,699, Products weight 8,399,497, images 312 files 33,264,161 bytes, JS 2 bundles lagbhag 1MB each, CSS 2 identical 341,603 each.

| No | Item | Purani value | Nayi value | Saboot | Haal |
|----|------|--------------|------------|--------|------|
| C01 | Video optimize | 21,136,178 bytes h264 baseline + mp3 audio | Same resolution/fps, visually lossless, no audio muted hai, faststart, poster | Size, SSIM/PSNR, live range | Pending |
| C02 | Images optimize | 312 files 33,264,161 bytes | q88 same ratio, max width 1920, sirf chhoti file rakho | Gintee, broken 0 | Pending |
| C03 | CSS/JS/fonts | Duplicate CSS, ttf/otf fonts | Ek CSS, woff2 fonts, gzip Pages par | Size, pages 200 | Pending |
| C04 | Lazy/priority + 320 overflow | loading lazy 256, Products 320 2px | Below fold lazy, hero priority, overflow 0 koshish | Responsive check | Pending |
| C05 | Stamp deploy | ?v=3 | ?v=4 live | Live 10/10 200, sweep zero | Pending |
