# Roadmap

- [x] Contact/payment replaced everywhere: WhatsApp 01060692738, Vodafone Cash 01095777342 instead of InstaPay, Facebook link instead of Instagram.
- [x] Site renamed to رُوزا (Roza in English text); prices on the four rebuilt pages are in Egyptian pounds.
- [x] Language switch (EN) works on home, birthday, sebou, memories, the designer and the 22 bilingual design demos.
- [ ] No English version exists for 7 design demos (blue-hydrangea, enchanted-palace, ivory-lace-royal, olive-grove, pearl-silk, unwritten-story, yaqout), the magazine page, the album order page (`public/memories/designs.html`) and the album guest demo; the source site has none either. Translate only if the user asks.
- [ ] Old address farhetnainvite.com still shows in the designer's link field, the album QR card and some share-image tags; replace once the user's own address is known.
- [ ] Confirm the mirrored pages (`/studio.html`, `/<design>/index.html`) are served after publishing (only checked in preview).
- [ ] The couple's own gift field in the designer still says InstaPay (it is the couple's account, not the shop's); change only if the user asks.
- [ ] Owner pages (/orders, /albums) exist but are unverified: waits on the owner signing up at /auth with rehabyasser009@gmail.com and confirming the email.
- [x] Imported from GitHub into this project; database, upload storage and email sign-in set up on this project's backend, designer/demos repointed to it.
- [x] Tested all pages and the order/upload flow; fixed missing album demo images and disabled email sign-in. Remaining problems are the open items above.
