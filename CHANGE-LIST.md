# Change List, Round 4 Optimization, Date 2026-12-28

Site: unibrother, Unibrothers Private Limited
Branch: changes/2026-12-28-optimize
Sardar ka hukm: website ko optimize karo specially video ko without losing quality.
Scope lock: video encode, images recompress/resize, duplicate CSS, font woff2, lazy/priority attributes, Products 320 overflow 2px, stamp ?v=4. Code/layout/animation/text same, quality kharab nahi.
Baseline: tracked total 61,472,355 bytes, video 21,136,178 bytes 1920x1080 30fps 65.92s muted autoplay hero, Home weight 30,287,699, Products weight 8,399,497, images 312 files 33,264,161 bytes, JS 2 bundles lagbhag 1MB each, CSS 2 identical 341,603 each.

| No | Item | Purani value | Nayi value | Saboot | Haal |
|----|------|--------------|------------|--------|------|
| C01 | Video optimize | 21,136,178 bytes h264 baseline + mp3 audio | Same resolution/fps, visually lossless, no audio muted hai, faststart, poster | Size, SSIM/PSNR, live range | Done |
| C02 | Images optimize | 312 files 33,264,161 bytes | q88 same ratio, max width 1920, sirf chhoti file rakho | Gintee, broken 0 | Done |
| C03 | CSS/JS/fonts | Duplicate CSS, ttf/otf fonts | Ek CSS, woff2 fonts, gzip Pages par | Size, pages 200 | Done |
| C04 | Lazy/priority + 320 overflow | loading lazy 256, Products 320 2px | Below fold lazy, hero priority, overflow 0 koshish | Responsive check | Done |
| C05 | Stamp deploy | ?v=3 | ?v=4 live | Live 10/10 200, sweep zero | Done |

Result: video AV1 11,254,313 bytes (pehle 21,136,178), SSIM All 0.987183, PSNR average 43.16 dB, 1920x1080 30fps same, fallback h264 stream copy 20,041,512 bytes quality identical, muted audio hata, poster laga. x264 CRF18 42,527,705 aur AV1 CRF32 22,532,890 bara nikla, rakha nahi.
Images 112 optimize, 23 png se webp, bari images 30,771,914 se 20,455,530 bytes. Kul site 61,472,355 se 60,790,951 bytes (AV1 fallback dono samait). Home asal load AV1 ke saath lagbhag 18.6MB (pehle 30.3MB), Products 8,399,497 se 5,956,575.
Local test 10/10 pages 200, errors 0, failed 0, external 0, broken images 0, video AV1 readyState 4 playing 1920x1080. Responsive 320/360/393/768/1024 Home Products Contact overflow 0, Products 320 wala 2px bhi theek.
Lighthouse nahi chalaya, local headless test aur page weight gintee saboot hai.
