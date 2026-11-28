# Sn-nice
TASK: Add small, lightweight "kids waving hi" animations to my existing "Programs & Age Groups" cards (Toddler Playgroup, Nursery Foundation, Kindergarten (LKG/UKG), Daycare & Creche). Do NOT redesign anything. Keep all existing text, fonts, colors, icons, spacing and card height exactly as they are.

ASSETS (I will place these in the project's images/assets folder; use whatever path fits the project):
- kid-wave.png : transparent PNG of one school kid waving (portrait, about 593x1107)
- group.png : transparent PNG of a group of 7 school kids (landscape, about 1227x1008)
If the images are large, create resized copies (kid ~300px wide, group ~500px wide, WebP) for faster loading.

PLACEMENT (the most important rule: NO extra space):
- Every card has empty space on its top-right (beside the icon/age pill). Put the kid there, inside the card, using position:absolute so the card height does not change at all.
- Make each card position:relative. Kid box: position:absolute; top:10px; right:14px; width:auto; height:96px on desktop, 72px on mobile (under 640px); overflow:hidden; pointer-events:none; z-index:1 (below text/buttons).
- Do not overlap the title, description, age pill or Enquire link. If space is tight on mobile, shrink the kid or hide the speech bubble but never push content down.
- Assignment: Card 1 and Card 3 use kid-wave.png. Card 2 uses group.png (height ~70px, since it is wider). Card 4 uses kid-wave.png mirrored (transform: scaleX(-1)).

ANIMATION:
1. Pop-up: when the card scrolls into view (IntersectionObserver, threshold 0.3, run once), the kid slides up from the bottom of its box (translateY(100%) to 0) in 0.7s with cubic-bezier(.2,1.4,.4,1). Stagger cards by 150ms.
2. Wave: after popping up, gently sway the kid forever: rotate -3deg to 3deg, transform-origin bottom center, 1.8s ease-in-out infinite.
3. Speech bubble: small white rounded pill (font-size 12px, bold, 2px #FACC15 border, small tail) placed to the left of the kid, scales in 0.4s after the pop-up. Texts: "Hi! 👋" (Toddler), "Hello Friends!" (Nursery), "Hi! 🎓" (Kindergarten), "Welcome! 😊" (Daycare).
4. On card hover, the sway gets faster (0.7s).
5. Respect prefers-reduced-motion: show kid and bubble static, no animation.

CODE QUALITY:
- Use only CSS + a few lines of vanilla JS (no new libraries). Reuse the project's existing framework/component structure; add one reusable component or class (e.g. .kid-peek) instead of copy-pasting.
- Add alt text to images (e.g. "Student waving hello") and aria-hidden on the bubble. Use loading="lazy" and decoding="async".
- Do not cause layout shift: give the kid box a fixed size.
- Test at 360px, 768px and 1280px widths and confirm no text overlap and no increase in card height.

When done, tell me which files you changed.
