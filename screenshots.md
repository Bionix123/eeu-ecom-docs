# Screenshots to capture

Every app screenshot in the docs is a gray placeholder under `images/app/`. Capture each one on the **demo** instance (`https://demo.sv1.eeu-ecom.app`) with populated data, then overwrite the file with the same name.

Defaults for every capture, unless the row says otherwise:

- **Viewport:** desktop 1440×900, browser zoom 100%, exported as PNG (crop to the app window, no browser chrome).
- **Theme:** light (user menu › Temă › Luminoasă). Language: Română.
- **User:** a Master Admin on a **Gold Plus** plan, so no screen is locked.
- **Data:** realistic Romanian names, no real customer phone numbers or emails visible (blur them if needed).
- Pages marked **after migration** must be captured only after the screen moved from iframe to React.

## Primii pași

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/home.png` | `index.mdx`, `acasa/acasa.mdx` | `/app` | Full Acasă: sidebar expanded, welcome with plan badge, quick actions, announcements, WhatsApp card, plan card, "Primii pași" and "Necesită atenție" below. | desktop | At least one announcement; one domain waiting DNS and one draft landing page so "Necesită atenție" is filled. |
| [ ] | `images/app/mobile-menu.png` | `primii-pasi/contul-tau.mdx` | `/app` | Phone layout with the side menu opened over Acasă, all groups visible. | mobile 390×844 | None. |

## Acasă

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/addons.png` | `acasa/add-ons.mdx` | `/app/addons` | **After migration.** Corecto panel with credit balance and the buy-credits form (100 lei selected, totals visible), GLS tab visible in the selector. Do not click buy or toggle GLS (Stripe). | desktop | Some Corecto credits. |
| [ ] | `images/app/calculator.png` | `acasa/calculator-pret.mdx` | `/app/calculator` | **After migration.** Shared settings filled, three offers (1 buc., 2 buc., 3+1) and the comparison table with the best offer badge. | desktop | Example: price 149/249/299, cost 35 lei, shipping 18, packing 3, return rate 15%, target ROAS 3. |

## Gestionare conținut

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/stores-list.png` | `continut/magazine.mdx` | `/app/stores` | Store list with both types (Site Startscale and Site propriu), domain statuses (one active, one "Așteaptă DNS-ul clientului"), plan usage next to "Adaugă magazin". | desktop | 2–3 stores. |
| [ ] | `images/app/store-wizard-type.png` | `continut/magazine.mdx` | `/app/stores/new` | Step "Tip de site" with both cards. Do not finish the wizard (it registers hostnames). | desktop | None. |
| [ ] | `images/app/store-overview.png` | `continut/magazine.mdx` | `/app/stores/{id}/overview` | Prezentare of a Site Startscale: section menu with the Site and Configurare groups, "Pune site-ul online" checklist, cards Landing pages, Comenzi, Tracking. | desktop | A CMS store with some landing pages and orders. |
| [ ] | `images/app/landing-pages-list.png` | `continut/landing-pages.mdx` | `/app/landing-pages?store={id}` | List filtered on one store (filter chip visible), mix of Publicat / Ciornă, the "…" menu of one row open. | desktop | 5+ landing pages. |
| [ ] | `images/app/landing-page-offer.png` | `continut/landing-pages.mdx` | `/app/landing-pages/{id}/offer` | Ofertă section: three prices, preț tăiat, livrare, multiplicator, and the "Ce vede clientul" preview. | desktop | Prices with a visible discount. |
| [ ] | `images/app/landing-page-embed.png` | `continut/landing-pages.mdx` | `/app/landing-pages/{id}/embed` | "Cod pentru site" of a Site propriu landing page with the three codes. | desktop | A landing page on an own-site store. |
| [ ] | `images/app/landing-page-upsells.png` | `continut/upsell-uri-si-recenzii.mdx` | `/app/landing-pages/{id}/upsells` | Both lists (În formular, După comandă) with at least one upsell each, with images, "Pornite" switch on. | desktop | 2 upsells with images. |
| [ ] | `images/app/products-list.png` | `continut/produse.mdx` | `/app/products` | Status filter on Activ, inventory value card above the list, forecast columns (Cerere / zi, Zile rămase) with at least one alert badge. | desktop | Products with stock, unit price and sales. |
| [ ] | `images/app/product-variants.png` | `continut/produse.mdx` | `/app/products/{id}/variants` | Variants table with stock, demand and days left; Meta Content ID visible. | desktop | A product with 3+ variants. |
| [ ] | `images/app/bundle-composition.png` | `continut/pachete.mdx` | `/app/bundles/{id}/composition` | Composition with 2 variants, quantities and stock per variant. | desktop | One bundle. |
| [ ] | `images/app/attachment-rule-editor.png` | `continut/reguli-de-atasare.mdx` | `/app/attachment-rules/new` | All four steps filled (gift at 2 pieces), effect panel on the right and "Testează o comandă" showing the gift applied. Do not save if it would change demo orders. | desktop | Two products with stock. |

## Site Startscale

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/store-domain-dns.png` | `site/domeniu-si-dns.mdx` | `/app/stores/{id}/domain` | Domain section of a store in "Așteaptă DNS-ul clientului": test address box and the DNS record box (CNAME, @, shops.eeu-ecom.app) with copy buttons and "Verifică DNS". | desktop | A CMS store whose DNS is not set. |
| [ ] | `images/app/store-design-colors.png` | `site/aspect.mdx` | `/app/stores/{id}/design` | Culori card: palette presets, primary/secondary/mode fields and the live preview of a product page. | desktop | A store with a logo. |
| [ ] | `images/app/page-builder.png` | `site/editor-pagini-produs.mdx` | `/app/landing-pages/{id}/content` | Editor with the panel list on the left (Galerie și preț open), desktop preview on the right, save state visible. | desktop | A landing page with images and content. |
| [ ] | `images/app/static-page-templates.png` | `site/pagini-statice.mdx` | `/app/stores/{id}/pages` | The "Adaugă din șablon" dialog open over the static pages list, one template marked "Adăugată". | desktop | A CMS store. |
| [ ] | `images/app/media-library.png` | `site/media.mdx` | `/app/stores/{id}/media` | Media grid with the "Nefolosite" filter or the details panel of one file ("Folosită în"). | desktop | 10+ media files. |
| [ ] | `images/app/store-returns.png` | `site/retururi.mdx` | `/app/stores/{id}/returns` | Return requests list with different statuses and one request open with its fields. Return form link active. | desktop | 2–3 return requests with fake data. |

## Operațiuni

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/orders-list.png` | `operatiuni/comenzi.mdx` | `/app/orders?tab=pending` (fila În așteptare) | Work tabs with "În așteptare" selected, search bar, filters, rows with the green Confirmă button, customer and internal note flags. Statistics panel collapsed. | desktop | 10+ pending orders. |
| [ ] | `images/app/orders-bulk-actions.png` | `operatiuni/comenzi.mdx` | `/app/orders` | Three orders selected and the bottom action bar visible. Do not run any action. | desktop | Any orders. |
| [ ] | `images/app/order-detail.png` | `operatiuni/comenzi.mdx` | `/app/orders/{id}` | Order page: header with status and sync icon, cards Produse, Client, Adresă de livrare, Livrare (with AWB), Detalii. | desktop | A confirmed order with AWB. |
| [ ] | `images/app/order-confirm-dialog.png` | `operatiuni/confirmarea-comenzilor.mdx` | `/app/orders` › Confirmă on a pending order | Confirm dialog with at least two warnings (recent orders, returned orders), personal data, address and recommended postcodes. Close without "Salvează și trimite" (Helpship). | desktop | A pending order of a customer with past and returned orders. |
| [ ] | `images/app/partials-list.png` | `operatiuni/partiale.mdx` | `/app/partials` | Partials list with statuses, "De:" agent names and the Confirmă button (one row showing "Poți confirma în X min" if possible). | desktop | 10+ partials. |
| [ ] | `images/app/partial-confirm-dialog.png` | `operatiuni/partiale.mdx` | `/app/partials` › Confirmă | Partial confirm dialog: customer data, landing page offer, product picker, address. Close without sending (Helpship). | desktop | A partial older than 10 minutes. |
| [ ] | `images/app/inbound-call.png` | `operatiuni/apeluri-inbound.mdx` | `/app/inbound-calls/{id}` | Call page with the waveform player and segments, transcript and the order card. | desktop | Not available on demo: capture on an instance with inbound calls (read only) or seed demo; blur the customer. |
| [ ] | `images/app/order-recoveries.png` | `operatiuni/recuperari-comenzi.mdx` | `/app/order-recoveries` | Stats cards, chart per day and the list with different statuses. | desktop | Needs the GLS add-on enabled; do not toggle it on demo (Stripe). Capture where it is already on, read only. |
| [ ] | `images/app/customer-detail.png` | `operatiuni/clienti.mdx` | `/app/customers/{id}` | Customer details with contact data, order statistics and the blacklist card showing a reason. | desktop | A blacklisted test customer. |
| [ ] | `images/app/ad-account-spend.png` | `operatiuni/conturi-de-ads.mdx` | `/app/ad-accounts/{id}/spend` | KPIs, chart per day, "Unde s-a cheltuit" and "Cheltuieli zilnice". | desktop | 30 days of ad spend on 2–3 landing pages. |
| [ ] | `images/app/ad-spend-import.png` | `operatiuni/conturi-de-ads.mdx` | `/app/ad-accounts/{id}/spend` › Importă CSV | Import preview after choosing a CSV: totals, rows to import and ignored rows with reasons. Close without importing. | desktop | A sample CSV with tagged (`#EEU{id}`) and untagged campaigns. |

## Analitică (all after migration)

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/analytics-orders.png` | `analitica/statistici-comenzi.mdx` | `/app/overview/orders` | Period "Ultimele 7 zile", KPI cards with deltas, confirmation bar, "Comenzi după status" on the Alertă tab. | desktop | Orders over the last 14 days in several statuses. |
| [ ] | `images/app/analytics-landing-page-offers.png` | `analitica/oferte-lp.mdx` | `/app/overview/landing-pages` | Tabel view, Active tab, 7 days, colored ROAS cells. | desktop | Ad spend and orders per day on several landing pages. |
| [ ] | `images/app/analytics-profit.png` | `analitica/analiza-afacere.mdx` | `/app/overview/profit` | Insights strip, KPI cards (profit with estimated part), "Unde merg banii" bar. | desktop | Paid, returned and open orders plus ad spend; unit prices set. |
| [ ] | `images/app/analytics-sales-roas.png` | `analitica/performanta-vanzari.mdx` | `/app/analytics/sales-roas` | Luna aceasta, all landing pages: ROAS comparison chart, KPI row, start of the daily table. | desktop | A month of orders and ad spend. |
| [ ] | `images/app/analytics-cost-profit.png` | `analitica/raport-venituri.mdx` | `/app/analytics/cost-profit` | Luna trecută, toggles visible, KPI cards, daily table with open days marked. | desktop | Previous month with paid orders, costs and ad spend. |
| [ ] | `images/app/analytics-return-rate-map.png` | `analitica/statistici-retururi.mdx` | `/app/analytics/return-rate-map` | Map in "Rată retur" mode with the county table below (sorted by Impact). | desktop | Returned and paid orders across many counties. |
| [ ] | `images/app/analytics-inventory.png` | `analitica/inventar-produse.mdx` | `/app/overview/inventory` | Stoc tab: KPI cards and the reorder list. | desktop | Products with stock, sales and unit prices; at least one variant to reorder. |

## Echipă

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/user-new.png` | `echipa/utilizatori.mdx` | `/app/users/new` | Form filled (fake name/email), temporary password generated, role "Agent call center" checked, inherited permissions visible in the matrix. Do not save, or delete the user after. | desktop | A role named "Agent call center". |
| [ ] | `images/app/role-permissions.png` | `echipa/roluri-si-permisiuni.mdx` | `/app/roles/{id}/permissions` | Permission matrix with groups expanded, one sensitive permission and one plan-locked permission visible if possible. | desktop | A custom role. |

## Setări (after migration)

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/settings-general.png` | `setari/general.mdx` | `/app/settings` | General tab: current period card and the Comenzi settings with the section save button. | desktop | None. |
| [ ] | `images/app/settings-shipping.png` | `setari/livrare.mdx` | `/app/settings/shipping` | Default courier, courier cards with price, return-rate threshold and Helpship courier, return-rate alerts. | desktop | Couriers configured. |

## Integrări (after Settings migration)

| Done | File | Docs page | App URL | What must be visible | Viewport | Data needed |
| --- | --- | --- | --- | --- | --- | --- |
| [ ] | `images/app/settings-api-keys.png` | `integrari/api.mdx` | `/app/settings/api` | API keys form and a list with one key (prefix only). Webhooks list may show a webhook.site URL. Never show a full key. | desktop | One test API key, revoked after. |
| [ ] | `images/app/settings-mcp.png` | `integrari/asistenti-ai.mdx` | `/app/settings/ai` | MCP server address with copy button, connection steps and the connected apps list. | desktop | One test connection, if possible. |
