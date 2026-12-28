# Change List, Round 2, Date 2026-12-28

Site: unibrother (LuxeCare front-end extract)
Branch: main, Sardar ki hidayat par seedha main push. Jaali ki change-check.yml workflow scope ki wajah se abhi pending hai, dobara try nahi ki gayi.
Scope lock, sirf ye files/sections badlenge: video/index.html poster reference 3 jagah, naya poster image, purana mp4 aur us ki manifest entry hatana, 10 pages par unified stamp ?v=1 se ?v=2, CHANGE-LIST.md, SITE-CONTEXT.md. Baqi kuch nahi badlega.
Baseline: HEAD afb0433, tree saaf, live ?v=1, 10/10 pages 200. Video page poster toota tha, mp4 file img src mein thi. T3 local test docs/local-test.json mein hai.

| No | Page/Section | Purani value | Nayi value | Saboot | Haal |
|----|--------------|--------------|------------|--------|------|
| C01 | Video, showroom introduction card poster | img src, CEList data image aur JSON-LD image teeno mein mp4 file | mp4 ke pehle frame se bani poster image showroom-introduction-poster.jpg, 720x1280, teeno jagah wahi | Live video page poster image 200, purani value search gintee 0 | Done |
| C02 | Saari 10 pages, asset stamp | ?v=1, kul 30 | ?v=2, kul 30 | Live 10/10 pages ?v=2 par 200, ?v=1 search gintee 0 | Done |

Unclear, client se poochna hai:
- Kuch nahi is round mein. Forms, branding, licence manual steps hain, is round se bahar.

Reviewer check:
- Har item preview par verify hua: live verify report mein hai
- Purani value ki poori site search gintee: 0
- Baseline se unrelated farq: koi nahi, diff sirf poster, stamp, manifest aur ye files
- Test pass: live 10/10 pages 200, poster 200, trackers 0, reference domain link tags 0

Gintee: Kul 2, Done 2, Partly 0, Not done 0
