# Screenshots to capture

Every app screenshot in the docs is a gray placeholder under `images/app/`. Capture each one on the **demo** instance (`https://demo.sv1.eeu-ecom.app`) with populated data, then overwrite the file with the same name.

Defaults for every capture, unless the row says otherwise:

- **Viewport:** desktop 1440×900, browser zoom 100%, exported as PNG (crop to the app window, no browser chrome).
- **Theme:** light (user menu › Temă › Luminoasă). Language: Română.
- **User:** a Master Admin on a **Gold Plus** plan, so no screen is locked.
- **Data:** realistic Romanian names, no real customer phone numbers or emails visible (blur them if needed).

## Primii pași

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/home.png` | `index.mdx`, `acasa/acasa.mdx` | `/app` | Full Acasă: sidebar expanded, welcome with plan badge, quick actions, announcements, WhatsApp card, plan card, "Primii pași" and "Necesită atenție" below. | desktop | At least one announcement; one domain waiting DNS and one draft landing page so "Necesită atenție" is filled. **Note:** Captured on demo; viewport-only, so «Primii pași» / «Necesită atenție» are below the fold (not rendered on demo: no pending DNS / draft LP). |
| [x] | `images/app/mobile-menu.png` | `primii-pasi/contul-tau.mdx` | `/app` | Phone layout with the side menu opened over Acasă, all groups visible. | mobile 390×844 | None. **Note:** Captured; the menu scrolls at 844 px, so Analitică is cut and Echipă is below. |

## Acasă

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/addons.png` | `acasa/add-ons.mdx` | `/app/addons` | Hero with "Corectare adrese" and "Recuperare GLS" numbers, the selector with both tabs ("Corectarea adreselor cu AI" selected, Activ / Inactiv badges), the Corecto panel with "Sold curent", "Tariful tău" and "Cumpără credite" (100 lei selected, Vei primi / TVA 21% / Total de plată visible). Do not click "Continuă la plată" or toggle GLS (Stripe). | desktop | Some Corecto credits; an instance where the GLS tab is shown. **Note:** Adapted: demo is an owner instance, Corecto shows «Nelimitat, incluse pe această instanță» (no Sold curent / Cumpără credite panel); both add-ons Inactiv. |
| [x] | `images/app/calculator.png` | `acasa/calculator-pret.mdx` | `/app/calculator` | Title "Calculator profit și ROI", "Setări comune" filled, three offers (1x, 2x, 3+1 with 4 Buc. livrate) and "Comparație oferte" with the "Cea mai profitabilă" badge. | desktop | Example: price 149/249/299, cost 35 lei, shipping 18, packing 3, return rate 15%, ROAS țintă 3. **Note:** Captured with the example values (149/249/299 4 buc., 35/18/3/15%/3); «Comparație oferte» is below the fold, the «Cea mai profitabilă» badge shows on the 2x card. Example values make 3+1 negative (−29,63 lei). |

## Gestionare conținut

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/stores-list.png` | `continut/magazine.mdx` | `/app/stores` | Store list with both types (Site Startscale and Site propriu), domain statuses (one active, one "Așteaptă DNS-ul clientului"), plan usage next to "Adaugă magazin". | desktop | 2–3 stores. **Note:** Adapted: demo has only one store (magazin-demo.ro, Site propriu, no domain status, no plan usage shown on Gold Plus). |
| [x] | `images/app/store-wizard-type.png` | `continut/magazine.mdx` | `/app/stores/new` | Step "Tip de site" with both cards. Do not finish the wizard (it registers hostnames). | desktop | None. |
| [ ] | `images/app/store-overview.png` | `continut/magazine.mdx` | `/app/stores/{id}/overview` | Prezentare of a Site Startscale: section menu with the Site and Configurare groups, "Pune site-ul online" checklist, cards Landing pages, Comenzi, Tracking. | desktop | A CMS store with some landing pages and orders. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [x] | `images/app/landing-pages-list.png` | `continut/landing-pages.mdx` | `/app/landing-pages?store={id}` | List filtered on one store (filter chip visible), mix of Publicat / Ciornă, the "…" menu of one row open. | desktop | 5+ landing pages. **Note:** Adapted: only 3 LPs, all Site propriu («Formular gata»), no Publicat/Ciornă mix; «…» menu of row 1 open. |
| [x] | `images/app/landing-page-offer.png` | `continut/landing-pages.mdx` | `/app/landing-pages/{id}/offer` | Ofertă section: three prices, preț tăiat, livrare, multiplicator, and the "Ce vede clientul" preview. | desktop | Prices with a visible discount. **Note:** Scrolled so Livrare and Multiplicator are visible (header scrolled out). |
| [x] | `images/app/landing-page-embed.png` | `continut/landing-pages.mdx` | `/app/landing-pages/{id}/embed` | "Cod pentru site" of a Site propriu landing page with the three codes. | desktop | A landing page on an own-site store. **Note:** Third code (upsell) only partly visible; demo LPs have no reviews / thank-you page so warnings show. |
| [x] | `images/app/landing-page-upsells.png` | `continut/upsell-uri-si-recenzii.mdx` | `/app/landing-pages/{id}/upsells` | Both lists (În formular, După comandă) with at least one upsell each, with images, "Pornite" switch on. | desktop | 2 upsells with images. **Note:** Adapted: demo has only one post-purchase upsell (no image) and none in the form. |
| [x] | `images/app/products-list.png` | `continut/produse.mdx` | `/app/products` | Status filter on Activ, inventory value card above the list, forecast columns (Cerere / zi, Zile rămase) with at least one alert badge. | desktop | Products with stock, unit price and sales. |
| [x] | `images/app/product-variants.png` | `continut/produse.mdx` | `/app/products/{id}/variants` | Variants table with stock, demand and days left (Meta Content ID is no longer shown). | desktop | A product with 3+ variants. **Note:** Adapted: no product has 3+ variants (Pernă ortopedică, 2 variants). |
| [ ] | `images/app/bundle-composition.png` | `continut/pachete.mdx` | `/app/bundles/{id}/composition` | Composition with 2 variants, quantities and stock per variant. | desktop | One bundle. **Note:** Skipped: demo has no bundle. |
| [x] | `images/app/attachment-rule-editor.png` | `continut/reguli-de-atasare.mdx` | `/app/attachment-rules/new` | All four steps filled (gift at 2 pieces), effect panel on the right and "Testează o comandă" showing the gift applied. Do not save if it would change demo orders. | desktop | Two products with stock. **Note:** Not saved. Scrolled to the bottom: steps 2–4, «Pe scurt» and «Testează o comandă» with the gift applied; step 1 is above the fold. |

## Site Startscale

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/store-domain-dns.png` | `site/domeniu-si-dns.mdx` | `/app/stores/{id}/domain` | Domain section of a store in "Așteaptă DNS-ul clientului": test address box and the DNS record box (CNAME, @, shops.eeu-ecom.app) with copy buttons and "Verifică DNS". | desktop | A CMS store whose DNS is not set. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [ ] | `images/app/store-design-colors.png` | `site/aspect.mdx` | `/app/stores/{id}/design` | Culori card: palette presets, primary/secondary/mode fields and the live preview of a product page. | desktop | A store with a logo. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [ ] | `images/app/page-builder.png` | `site/editor-pagini-produs.mdx` | `/app/landing-pages/{id}/content` | Editor with the panel list on the left (Galerie și preț open), desktop preview on the right, save state visible. | desktop | A landing page with images and content. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [ ] | `images/app/static-page-templates.png` | `site/pagini-statice.mdx` | `/app/stores/{id}/pages` | The "Adaugă din șablon" dialog open over the static pages list, one template marked "Adăugată". | desktop | A CMS store. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [ ] | `images/app/media-library.png` | `site/media.mdx` | `/app/stores/{id}/media` | Media grid with the "Nefolosite" filter or the details panel of one file ("Folosită în"). | desktop | 10+ media files. **Note:** Skipped: demo has no Site Startscale (CMS) store. |
| [ ] | `images/app/store-returns.png` | `site/retururi.mdx` | `/app/stores/{id}/returns` | Return requests list with different statuses and one request open with its fields. Return form link active. | desktop | 2–3 return requests with fake data. **Note:** Skipped: demo has no Site Startscale (CMS) store. |

## Operațiuni

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/orders-list.png` | `operatiuni/comenzi.mdx` | `/app/orders?tab=pending` (fila În așteptare) | Work tabs with "În așteptare" selected, search bar, filters, rows with the green Confirmă button, customer and internal note flags. Statistics panel collapsed. | desktop | 10+ pending orders. **Note:** After the UI update. The table overflows ~250 px at 1440, so the Confirmă column is off-screen (recapture after fix). `?tab=pending` did not preselect the tab; clicked «În așteptare». |
| [x] | `images/app/orders-bulk-actions.png` | `operatiuni/comenzi.mdx` | `/app/orders` | Three orders selected and the bottom action bar visible. Do not run any action. | desktop | Any orders. |
| [x] | `images/app/order-detail.png` | `operatiuni/comenzi.mdx` | `/app/orders/{id}` | Order page: header with status and sync icon, cards Produse, Client, Adresă de livrare, Livrare (with AWB), Detalii. | desktop | A confirmed order with AWB. **Note:** Adapted: no order on demo has an AWB (Livrare card shows courier only). |
| [x] | `images/app/order-confirm-dialog.png` | `operatiuni/confirmarea-comenzilor.mdx` | `/app/orders` › Confirmă on a pending order | Confirm dialog with at least two warnings (recent orders, returned orders), personal data, address and recommended postcodes. Close without "Salvează și trimite" (Helpship). | desktop | A pending order of a customer with past and returned orders. **Note:** Order #73. Not sent. Banner «Comanda nu mai poate fi confirmată…» shows (demo orders were never sent to Helpship); no recommended postcodes. |
| [x] | `images/app/partials-list.png` | `operatiuni/partiale.mdx` | `/app/partials` | Partials list with statuses, "De:" agent names and the Confirmă button (one row showing "Poți confirma în X min" if possible). | desktop | 10+ partials. **Note:** After the UI update; the Confirmare column is partly cut (table overflow). No «Poți confirma în X min» row on demo. |
| [x] | `images/app/partial-confirm-dialog.png` | `operatiuni/partiale.mdx` | `/app/partials` › Confirmă | Partial confirm dialog: customer data, landing page offer, product picker, address. Close without sending (Helpship). | desktop | A partial older than 10 minutes. **Note:** Partial #15. Not sent. |
| [ ] | `images/app/inbound-call.png` | `operatiuni/apeluri-inbound.mdx` | `/app/inbound-calls/{id}` | Call page with the waveform player and segments, transcript and the order card. | desktop | Not available on demo: capture on an instance with inbound calls (read only) or seed demo; blur the customer. **Note:** Skipped: inbound calls not enabled on demo (API 403). |
| [ ] | `images/app/order-recoveries.png` | `operatiuni/recuperari-comenzi.mdx` | `/app/order-recoveries` | Stats cards, chart per day and the list with different statuses. | desktop | Needs the GLS add-on enabled; do not toggle it on demo (Stripe). Capture where it is already on, read only. **Note:** Skipped: GLS recovery add-on inactive on demo (API 403). |
| [x] | `images/app/customer-detail.png` | `operatiuni/clienti.mdx` | `/app/customers/{id}` | Customer details with contact data, order statistics and the blacklist card showing a reason. | desktop | A blacklisted test customer. **Note:** Constantin Stoica (blacklisted); order statistics are 0 (his only order is excluded). |
| [x] | `images/app/ad-account-spend.png` | `operatiuni/conturi-de-ads.mdx` | `/app/ad-accounts/{id}/spend` | KPIs, chart per day, "Unde s-a cheltuit" and "Cheltuieli zilnice". | desktop | 30 days of ad spend on 2–3 landing pages. |
| [x] | `images/app/ad-spend-import.png` | `operatiuni/conturi-de-ads.mdx` | `/app/ad-accounts/{id}/spend` › Importă CSV | Import preview after choosing a CSV: totals, rows to import and ignored rows with reasons. Close without importing. | desktop | A sample CSV with tagged (`#EEU{id}`) and untagged campaigns. **Note:** Preview (dry run) of a sample CSV built in the browser; not imported. |

## Analitică

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/analytics-orders.png` | `analitica/statistici-comenzi.mdx` | `/app/overview/orders?period=7d` | Period "Ultimele 7 zile", the five KPI cards with deltas, "Rată confirmare" bar and "Rată retur" with the "încă pe drum" note, then "Necesită atenție" and "Comenzi după status" side by side. | desktop | Orders over the last 14 days in several statuses, some in transit and some in alert. **Note:** «Comenzi după status» shows only Confirmată and Anulată. |
| [x] | `images/app/analytics-landing-page-offers.png` | `analitica/oferte-lp.mdx` | `/app/overview/landing-pages` | Tabel view, "Active" tab with its count, 7 zile, Calendaristice, ROAS legend and colored ROAS cells, the "Medie" column. | desktop | Ad spend and orders per day on several landing pages. |
| [x] | `images/app/analytics-profit.png` | `analitica/analiza-afacere.mdx` | `/app/overview/profit` | Period "Ultimele 7 zile", the open-days line, "Ce ar trebui să știi" strip, KPI cards ("Profit total" with Real / Estimat and the estimated badge), "Unde se duc banii" bar. | desktop | Paid, returned and open orders plus ad spend; unit prices set. **Note:** «Unde se duc banii» is below the fold. |
| [x] | `images/app/analytics-sales-roas.png` | `analitica/performanta-vanzari.mdx` | `/app/analytics/sales-roas` | Luna aceasta with the ‹ › arrows, all landing pages: KPI row (Cost reclame, Vânzări, ROAS, Comenzi), "ROAS pe zile, pe landing page" chart, start of the "Pe zile" table. | desktop | A month of orders and ad spend on 3+ landing pages. |
| [x] | `images/app/analytics-cost-profit.png` | `analitica/raport-venituri.mdx` | `/app/analytics/cost-profit?period=last_month` | Luna trecută, the "Date reale, fără estimări" note, KPI cards (Venit încasat … Rată retur, with TVA de plată), "Pe zile" table with yellow dots on open days. | desktop | Previous month with paid orders, a few still open, costs and ad spend. **Note:** No yellow dots visible in the first rows; KPI values are truncated («6.554,3…»). |
| [x] | `images/app/analytics-return-rate-map.png` | `analitica/statistici-retururi.mdx` | `/app/analytics/return-rate-map` | Ultimele 30 de zile, the four cards (Rată retur with the in-transit note), map in "Rată retur" with a county tooltip open, the "Județe" table below ordered by Impact. | desktop | Returned and paid orders across many counties, some still in transit. **Note:** Tooltip on Timiș; the «Județe» table is below the fold. |
| [x] | `images/app/analytics-county-detail.png` | `analitica/statistici-retururi.mdx` | `/app/analytics/return-rate-map/counties/{code}` (e.g. `/counties/B`) | County page: the cards (Rată retur, Cotă din comenzi, Comenzi, Returnate, Pe drum) and the tables Pe produse, Pe landing page-uri, Pe curieri. | desktop | A county with orders on 2+ products and 2 couriers. **Note:** Timiș (`/counties/TM`); the couriers table is partly below the fold. |
| [x] | `images/app/analytics-inventory.png` | `analitica/inventar-produse.mdx` | `/app/overview/inventory` | "Stoc și vânzări" tab: the "Calculat cu" settings line, the five KPI cards and the "De reaprovizionat" list. | desktop | Products with stock, sales and unit prices; at least one variant to reorder. |

## Echipă

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/user-new.png` | `echipa/utilizatori.mdx` | `/app/users/new` | Form filled (fake name/email), temporary password generated, role "Agent call center" checked, inherited permissions visible in the matrix. Do not save, or delete the user after. | desktop | A role named "Agent call center". **Note:** Adapted: no «Agent call center» role on demo, «Store Owner» ticked. Not saved. |
| [x] | `images/app/role-permissions.png` | `echipa/roluri-si-permisiuni.mdx` | `/app/roles/{id}/permissions` | Permission matrix with groups expanded, one sensitive permission and one plan-locked permission visible if possible. | desktop | A custom role. **Note:** Adapted: no custom role, Store Owner shown; no plan-locked permission on Gold Plus. |

## Setări

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/settings-general.png` | `setari/general.mdx` | `/app/settings` | General tab: "Perioadă curentă" card and the "Comenzi" card with its Salvează button. | desktop | None. **Note:** Salvează of the Comenzi card is below the fold. |
| [x] | `images/app/settings-shipping.png` | `setari/livrare.mdx` | `/app/settings/shipping` | "Curier implicit", the "Curieri" cards (Preț livrare, Prag rată retur (%), Curier Helpship, Istoric costuri) with "Istoric preț ambalare" in the header, "Alerte rată retur". | desktop | Couriers configured. **Note:** Shows the demo Helpship warnings under GLS. |
| [x] | `images/app/settings-cost-history.png` | `setari/livrare.mdx` | `/app/settings/shipping/couriers/{id}/costs` | "Istoric costuri {curier}": "Adaugă un preț" form, "Cronologie" bar and the "Istoric" table with an "Actual" row (and a "Programat" one if possible). Do not add or delete prices. The packing history (`/app/settings/shipping/packing-costs`) looks the same. | desktop | A courier with 2–3 prices in its history. **Note:** Adapted: GLS has a single price (from 10 dec. 2026), no Programat row. |

## Integrări

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [x] | `images/app/settings-api-keys.png` | `integrari/api/autentificare.mdx` | `/app/settings/api` | "API și Webhooks" tab: Webhooks form and list, "Chei API" form and a list with one key (prefix only). Webhooks list may show a webhook.site URL. Never show a full key. | desktop | One test API key, revoked after. **Note:** Adapted: empty state (no key/webhook created on demo). |
| [x] | `images/app/settings-mcp.png` | `integrari/asistenti-ai.mdx` | `/app/settings/ai` | "Asistenți AI (MCP)": server address with copy button, connection steps, "Aplicațiile conectate" list. | desktop | One test connection, if possible. **Note:** No connected app. |
