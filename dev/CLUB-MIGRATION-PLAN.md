# Cultivators Club becomes the main store — migration plan (Dec 2026)

Owner's decisions (9 Dec 2026):
- Same Shopify store; thecultivatorsclub.store becomes the primary domain.
- thewildvault.xyz kept ~12 months as a redirect, then allowed to lapse.
- WRC clothing: one small corner on the Club site, best sellers only.
- Grow gear, dab gear, Shinsei 3D items, e-book, flag/banner, torch, clone shippers: archived.
  WRC accessories (gaiter, thongs, graffiti snapback) archived too. Club accessories STAY.
- Members-only entry screen removed. A classy landing page stays (port of the current Netlify one).
- WRC Christmas sale ended early on 9 Dec (discounts expired, theme code removed, cleanup task deleted).

## WRC corner (8, by sales)
No Crime Tee (5 sold), Green Eggs and Hash (5), Tropic Bay Temptress Tee (3),
WRC Stamp Fleece Trackies (2), WRC Stamp Sweater (2), SYLG Tee (2),
Oversized WRC Stamp Tee (2), Keeper Tee — Selection Series (genetics tie-in).
Every other WRC item is archived (not deleted — can come back any time).

## Stages
1. Crew portal off the main domain: deploy the Netlify site (crew/apply/admin) to
   crew.thecultivatorsclub.store; owner adds one CNAME. Update links in emails/edge functions
   that point at thecultivatorsclub.store/crew or /apply. Resend DNS records untouched.
2. Theme: Club look becomes the default everywhere (is_club_page always true),
   homepage = ported landing page (manifesto, pillars, monogram) + Core / Uniform / Collabs /
   Accessories + small "WRC" tile. Entry gate (#vault-gate in templates/collection.liquid) removed.
   Wild Vault header/home sections, Vault Radio and Grow Empire/games pages retired.
   New collection `wrc` (the 8 tees etc.) on a Club-styled page. Built and previewed on an
   unpublished copy of the theme before going live.
3. Shopify settings: store name, sender name, policies, checkout branding, order emails,
   statement descriptor. Owner does anything involving payments/bank.
4. Switch: owner points thecultivatorsclub.store + www at Shopify in DNS, sets it primary in
   Shopify; thewildvault.xyz stays connected so Shopify redirects it. URL redirects for retired
   collections (/collections/merch → /collections/wrc, accessories-grow-gear → /, etc.).
5. Archive the products listed above; delete empty collections; update Instagram/Discord/Willow links.

## Verify
Phone-size (375px) checks of home, collection, product, cart, checkout handoff on the new domain;
old thewildvault.xyz URLs land on the right Club pages; Club signup emails still send.
