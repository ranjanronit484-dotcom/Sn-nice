In my website project there is a new file hi-kids.js (same folder as index.html). It is self-contained: it adds a small animated kid (pop-up, wave or bob, and a speech bubble) to the top-right corner of the 4 program cards in the "Programs & Age Groups" section: Toddler Playgroup, Nursery Foundation, Kindergarten (LKG/UKG), Daycare & Creche.

Do this and nothing else:
1. Add <script src="hi-kids.js" defer></script> just before </body> in the page that has that section.
2. Do NOT edit hi-kids.js, and do not change any existing text, colors, fonts, icons or card height.
3. Open the site on desktop and on a 360px-wide mobile view and check that: the kid appears in the top-right of each of the 4 cards; the speech bubble does not cover the icon, age pill or title; and the card height has not increased.
4. If a card is not detected, add data-hi-card="toddler", "nursery", "kindergarten" or "daycare" to that card's outer div. Do not change anything else.
5. Tell me which files you changed.



# Sn-nice
TASK: Add small, lightweight "kids waving hi" animations to my existing "Programs & Age Groups" cards (Toddler Playgroup, Nursery Foundation, Kindergarten (LKG/UKG), Daycare & Creche). Do NOT redesign anything. Keep all existing text, fonts, colors, icons, spacing and card height exactly as they are.

ASSETS (I will place these in the project's images/assets folder; use whatever path fits the project):
- kid-wave.png : transparent PNG of one school kid waving (portrait, about 593x1107)
- group.png : transparent PNG of a group of 7 school kids (landscape, about 1227x1008)
If the images are large, create resized copies (kid ~300px wide, group ~500px wide, WebP) for faster loading.
n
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





giraffe 

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SN Nice Kids School — Boring Road, Patna</title>
  <style>
    :root {
      --navy: #162b63;
      --navy-dark: #0f1f4a;
      --amber: #f59e0b;
      --amber-light: #fef3c7;
      --bg-page: #f8fafc;
      --card-bg: #ffffff;
      --text-main: #0f172a;
      --text-muted: #64748b;
      --border-soft: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.5;
      overflow-x: hidden;
    }

    /* ===== TOP HEADER ===== */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: #ffffff;
      border-bottom: 1px solid var(--border-soft);
      padding: 12px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: var(--amber-light);
      border: 2px solid var(--amber);
      display: grid;
      place-items: center;
      font-weight: 800;
      color: var(--navy);
      font-size: 15px;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 16px;
      font-weight: 800;
      letter-spacing: 0.02em;
      color: var(--text-main);
    }

    .brand-sub {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .phone-pill {
      background: var(--amber-light);
      color: #92400e;
      font-weight: 700;
      font-size: 13px;
      padding: 8px 14px;
      border-radius: 999px;
      text-decoration: none;
      white-space: nowrap;
    }

    .login-btn {
      background: var(--navy);
      color: #ffffff;
      font-weight: 700;
      font-size: 13px;
      padding: 8px 16px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
    }

    .menu-btn {
      background: transparent;
      border: 1px solid var(--border-soft);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 18px;
      cursor: pointer;
      color: var(--text-main);
    }

    /* ===== PAGE SECTIONS ===== */
    .container {
      max-width: 920px;
      margin: 0 auto;
      padding: 36px 20px;
    }

    .hero-spacer {
      background: #ffffff;
      border: 1px solid var(--border-soft);
      border-radius: 20px;
      padding: 36px 28px;
      margin-bottom: 36px;
      text-align: center;
    }

    .hero-spacer h1 {
      font-size: 28px;
      color: var(--navy);
      margin-bottom: 8px;
    }

    .hero-spacer p {
      color: var(--text-muted);
      font-size: 15px;
    }

    .section-tag {
      display: inline-block;
      background: var(--amber-light);
      color: #b45309;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.06em;
      padding: 6px 14px;
      border-radius: 999px;
      text-transform: uppercase;
      margin-bottom: 12px;
    }

    .admission-header {
      text-align: center;
      margin-bottom: 24px;
    }

    .admission-header h2 {
      font-size: 32px;
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 8px;
    }

    .admission-header p {
      color: var(--text-muted);
      max-width: 560px;
      margin: 0 auto;
      font-size: 14px;
    }

    .package-card {
      background: var(--card-bg);
      border: 1px solid var(--border-soft);
      border-radius: 20px;
      padding: 28px;
      margin-bottom: 24px;
      box-shadow: 0 6px 24px rgba(15, 23, 42, 0.04);
    }

    .package-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    .package-kicker {
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .age-pill {
      font-size: 12px;
      font-weight: 700;
      color: var(--navy);
      background: #eff6ff;
      padding: 4px 12px;
      border-radius: 999px;
    }

    .package-title {
      font-size: 22px;
      font-weight: 800;
      margin-bottom: 8px;
    }

    .discount-tag {
      display: inline-block;
      background: #fef9c3;
      color: #854d0e;
      font-size: 12px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 8px;
      margin-bottom: 12px;
    }

    .package-desc {
      color: var(--text-muted);
      font-size: 14px;
      margin-bottom: 18px;
    }

    .price-row {
      display: flex;
      align-items: baseline;
      gap: 6px;
      margin-bottom: 10px;
    }

    .price-amount {
      font-size: 28px;
      font-weight: 800;
      color: var(--text-main);
    }

    .price-period {
      font-size: 13px;
      color: var(--text-muted);
    }

    .feature-list {
      list-style: none;
      margin: 20px 0;
      display: grid;
      gap: 10px;
    }

    .feature-list li {
      font-size: 14px;
      color: #334155;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .feature-list li::before {
      content: "✦";
      color: #0d9488;
      font-weight: 700;
    }

    .daycare-cta {
      display: block;
      width: 100%;
      text-align: center;
      background: var(--navy);
      color: #ffffff;
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 0.04em;
      padding: 14px 20px;
      border-radius: 12px;
      text-decoration: none;
      margin-top: 16px;
    }

    /* Dark Navy Section Where Giraffe Hides */
    .day-in-life-section {
      background: linear-gradient(135deg, var(--navy-dark), var(--navy));
      color: #ffffff;
      border-radius: 24px;
      padding: 40px 28px;
      margin-top: 28px;
    }

    .explorer-pill {
      display: inline-block;
      background: rgba(255, 255, 255, 0.12);
      color: #fde68a;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.08em;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 14px;
    }

    .day-in-life-section h2 {
      font-size: 28px;
      font-weight: 800;
      margin-bottom: 10px;
    }

    .day-in-life-section p {
      color: #cbd5e1;
      font-size: 14px;
      max-width: 620px;
      margin-bottom: 20px;
    }

    .stage-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }

    .stage-tab {
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      border: 1px solid rgba(255, 255, 255, 0.2);
      background: rgba(255, 255, 255, 0.08);
      color: #ffffff;
    }

    .stage-tab.active {
      background: var(--amber);
      color: #0f172a;
      border-color: var(--amber);
    }

    .schedule-slot {
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 14px;
      padding: 14px 18px;
      display: flex;
      gap: 16px;
      align-items: center;
      font-size: 14px;
    }

    .schedule-time {
      color: #fbbf24;
      font-weight: 700;
      white-space: nowrap;
    }

    /* ===== SIDE-PEEKING GIRAFFE WIDGET ===== */
    .sn-giraffe-peek {
      position: fixed;
      right: 0;
      bottom: 14%;
      z-index: 999;
      display: flex;
      align-items: center;
      transform: translateX(105%);
      opacity: 0;
      pointer-events: none;
      transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.35s ease;
    }

    .sn-giraffe-peek.is-visible {
      transform: translateX(0%);
      opacity: 1;
      pointer-events: auto;
    }

    .sn-giraffe-peek.is-visible:hover {
      transform: translateX(-6px);
    }

    .sn-giraffe-sign {
      background: #fef3c7;
      border: 2.5px solid #d97706;
      border-radius: 14px;
      padding: 10px 14px;
      margin-right: -12px;
      box-shadow: 0 10px 22px rgba(30, 58, 138, 0.14);
      text-align: center;
      cursor: pointer;
      transform: rotate(-3deg);
      transition: transform 0.3s ease, background 0.2s ease;
      text-decoration: none;
    }

    .sn-giraffe-peek:hover .sn-giraffe-sign {
      transform: rotate(0deg) scale(1.04);
      background: #fde68a;
    }

    .sn-giraffe-sign-title {
      display: block;
      font-weight: 800;
      font-size: 13px;
      color: #1e3a8a;
      line-height: 1.2;
    }

    .sn-giraffe-sign-sub {
      display: block;
      font-weight: 700;
      font-size: 11px;
      color: #b45309;
      margin-top: 2px;
    }

    .sn-giraffe-svg {
      width: 96px;
      height: 135px;
      display: block;
      transform-origin: bottom right;
    }

    .sn-giraffe-peek.is-visible .sn-giraffe-svg {
      animation: giraffeIdleSway 3.5s ease-in-out infinite;
    }

    @keyframes giraffeIdleSway {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(-3.5deg); }
    }

    @media (max-width: 640px) {
      .phone-pill {
        display: none;
      }
      .sn-giraffe-peek {
        bottom: 10%;
        transform: translateX(105%) scale(0.8);
        transform-origin: bottom right;
      }
      .sn-giraffe-peek.is-visible {
        transform: translateX(0%) scale(0.8);
      }
    }
  </style>
</head>
<body>

  <header class="site-header">
    <div class="brand-group">
      <div class="brand-badge">SN</div>
      <div>
        <div class="brand-title">SN NICE KIDS SCHOOL</div>
        <div class="brand-sub">PLAY &amp; PREPARATORY • BORING ROAD, PATNA</div>
      </div>
    </div>
    <div class="header-actions">
      <a href="tel:+919431000000" class="phone-pill">+91 94310 00000</a>
      <button type="button" class="login-btn">LOGIN</button>
      <button type="button" class="menu-btn" aria-label="Menu">☰</button>
    </div>
  </header>

  <main class="container">
    <section class="hero-spacer">
      <h1>Welcome to SN Nice Kids School</h1>
      <p>Scroll down past this top section to see the giraffe peek in from the right edge through the admission &amp; daycare cards.</p>
    </section>

    <section id="admissions">
      <div class="admission-header">
        <span class="section-tag">Transparent Admission Structure</span>
        <h2>Packages of Admission (₹)</h2>
        <p>Clear, flexible tuition packages with zero hidden fees for parents in Patna. Includes special sibling and seasonal discounts.</p>
      </div>

      <article class="package-card">
        <div class="package-top">
          <span class="package-kicker">Sensory &amp; Social</span>
          <span class="age-pill">Playgroup (1.5 – 2.5 Yrs)</span>
        </div>
        <h3 class="package-title">Toddler Playgroup Scholar</h3>
        <span class="discount-tag">Early Bird ₹300 OFF</span>
        <p class="package-desc">Sensory exploration, motor development, rhyme circles, and caring toilet mentorship.</p>
        <div class="price-row">
          <span class="price-amount">₹2,500</span>
          <span class="price-period">/ Monthly</span>
        </div>
        <ul class="feature-list">
          <li>Sensory exploration toys</li>
          <li>Cozy AC nap cots</li>
          <li>Warm freshly cooked meals</li>
          <li>Homework assistance</li>
          <li>Indoor activity playground</li>
        </ul>
        <a href="#day-in-life-section" class="daycare-cta">APPLY FOR FULL-DAY DAYCARE &amp; ACTIVITY</a>
      </article>
    </section>

    <section id="day-in-life-section" class="day-in-life-section">
      <span class="explorer-pill">INTERACTIVE CURRICULUM EXPLORER</span>
      <h2>A Day in the Life at SN Nice Kids School</h2>
      <p>Explore how each joyful minute is planned for brain stimulation, physical movement, healthy meals, and cheerful social play.</p>
      <div class="stage-tabs">
        <span class="stage-tab">Toddler Playgroup</span>
        <span class="stage-tab active">Nursery</span>
        <span class="stage-tab">Kindergarten</span>
      </div>
      <div class="schedule-slot">
        <span class="schedule-time">09:00 AM – 09:30 AM</span>
        <span>Assembly &amp; Good Morning Circle</span>
      </div>
    </section>
  </main>

  <!-- Side-Peeking Giraffe Companion -->
  <div id="snGiraffePeek" class="sn-giraffe-peek" aria-label="Admissions Open">
    <a href="#admissions" class="sn-giraffe-sign">
      <span class="sn-giraffe-sign-title">Admissions Open!</span>
      <span class="sn-giraffe-sign-sub">Playgroup – KG</span>
    </a>

    <svg class="sn-giraffe-svg" viewBox="0 0 110 155" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M115 150 C92 125, 72 92, 62 56 L36 62 C46 105, 68 138, 92 155 Z" fill="#FBBF24" stroke="#B45309" stroke-width="2.5"/>
      <circle cx="56" cy="84" r="5" fill="#D97706"/>
      <circle cx="71" cy="104" r="6.5" fill="#D97706"/>
      <circle cx="62" cy="122" r="4.5" fill="#D97706"/>
      <circle cx="85" cy="130" r="6" fill="#D97706"/>
      <line x1="40" y1="24" x2="36" y2="11" stroke="#B45309" stroke-width="3" stroke-linecap="round"/>
      <circle cx="36" cy="10" r="3.8" fill="#92400E"/>
      <line x1="53" y1="22" x2="54" y2="9" stroke="#B45309" stroke-width="3" stroke-linecap="round"/>
      <circle cx="54" cy="8" r="3.8" fill="#92400E"/>
      <ellipse cx="27" cy="29" rx="7" ry="4" transform="rotate(-25 27 29)" fill="#FBBF24" stroke="#B45309" stroke-width="2"/>
      <ellipse cx="66" cy="27" rx="7" ry="4" transform="rotate(20 66 27)" fill="#FBBF24" stroke="#B45309" stroke-width="2"/>
      <rect x="27" y="21" width="38" height="42" rx="19" fill="#FDE047" stroke="#B45309" stroke-width="2.5"/>
      <rect x="25" y="42" width="34" height="21" rx="10.5" fill="#FEF3C7" stroke="#B45309" stroke-width="2"/>
      <circle cx="36" cy="49" r="1.6" fill="#92400E"/>
      <circle cx="46" cy="49" r="1.6" fill="#92400E"/>
      <path d="M36 55 Q41 59 47 55" stroke="#92400E" stroke-width="2" stroke-linecap="round"/>
      <circle cx="36" cy="34" r="3" fill="#1E293B"/>
      <circle cx="35" cy="33" r="1" fill="#FFFFFF"/>
      <circle cx="52" cy="34" r="3" fill="#1E293B"/>
      <circle cx="51" cy="33" r="1" fill="#FFFFFF"/>
      <circle cx="31" cy="40" r="3" fill="#FCA5A5" opacity="0.75"/>
      <circle cx="56" cy="40" r="3" fill="#FCA5A5" opacity="0.75"/>
      <rect x="18" y="74" width="22" height="13" rx="6.5" fill="#FBBF24" stroke="#B45309" stroke-width="2.2"/>
      <path d="M18 77 H24 V85 H18 Z" fill="#78350F"/>
    </svg>
  </div>

  <script>
    (function () {
      const giraffe = document.getElementById('snGiraffePeek');
      if (!giraffe) return;

      const START_SCROLL_PX = 140;

      function getStopPoint() {
        const explicitTarget = document.getElementById('day-in-life-section');
        if (explicitTarget) {
          return explicitTarget.offsetTop - window.innerHeight * 0.65;
        }

        const headings = document.querySelectorAll('h1, h2, h3');
        for (const h of headings) {
          if (h.textContent && h.textContent.toLowerCase().includes('day in the life')) {
            const section = h.closest('section, div') || h;
            const rectTop = section.getBoundingClientRect().top + window.scrollY;
            return rectTop - window.innerHeight * 0.65;
          }
        }

        return document.documentElement.scrollHeight * 0.65;
      }

      function updateGiraffeVisibility() {
        const currentScroll = window.scrollY || window.pageYOffset;
        const stopScrollPx = getStopPoint();

        if (currentScroll >= START_SCROLL_PX && currentScroll <= stopScrollPx) {
          giraffe.classList.add('is-visible');
        } else {
          giraffe.classList.remove('is-visible');
        }
      }

      window.addEventListener('scroll', updateGiraffeVisibility, { passive: true });
      window.addEventListener('resize', updateGiraffeVisibility, { passive: true });
      updateGiraffeVisibility();
    })();
  </script>
</body>
</html>



