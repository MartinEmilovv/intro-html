# Product Brief: AI for Freight Forwarding in Bulgaria

_Status: early idea · Last updated: 2026-11-04_

## Vision

A SaaS product that brings AI into the daily work of Bulgarian freight forwarding
companies, cutting the manual effort spent on quoting, email, data entry and sales
analysis.

## Target customers

Freight forwarding companies operating in Bulgaria (road transport first), whose
staff handle a high volume of transport requests by email and re-key data into
their transport/forwarding software.

## Core capabilities

### 1. Offer automation
- Read incoming transport requests (typically by email).
- Draft a price offer for the customer.

### 2. Email reply automation
- Draft replies to customer and carrier emails about a specific transport
  (offers, follow-ups, clarifications), for a person to review and send.

### 3. Data entry automation
- Extract the transport details from the offer/email (route, dates, cargo,
  weight, truck type, price, etc.).
- Enter them into the forwarding software the company already uses, so staff
  don't re-type them.

### 4. Transport orders (заявки) after the client confirms
- **Client side:** draft an email asking the client to send an official
  заявка за транспорт, with a pre-filled заявка attached (agreed terms and the
  forwarder's **selling price**) that the client only needs to sign and stamp.
  When the signed заявка comes back, check it against the agreed terms.
- **Carrier side:** generate and send the заявка към превозвач with the
  carrier's **net price** (taken from the carrier's own confirmation), truck and
  trailer plates, and terms (CMR, payment period).
- Guard rule: the selling price never appears on a carrier document, and the
  carrier price never appears on a client document.
- Data from both signed заявки is filled into the TMS order.

### 5. Sales intelligence
For a new request, show a summary of similar past transports:
- What the company **sold** similar transports for (customer price).
- What the **net offer** from the trucking company (carrier cost) was.
- From these, the margin, to help price the new offer.

## Delivery approach

No new software for the forwarder to adopt: the product lives inside the two
places they already work.

- **Email add-in (Outlook / Gmail):** where offers, replies, заявки and the
  price summary appear. One build covers almost every customer. This is the
  first thing to build and the way customers try the product.
- **TMS integrations:** built one TMS at a time, starting with the most common
  among early customers. Per TMS, in order of preference: API, import file
  (CSV/Excel/XML), browser extension that fills the order form, copy-paste
  output as a fallback.
- **Price history without a TMS integration:** a one-time export from the TMS
  or Excel, so sales intelligence works before any TMS integration exists.
- **Behind the scenes:** our own backend (AI, price history, price-separation
  checks) and a small admin page for settings, users and заявка templates.
  Forwarders don't work in it day to day.
- **Possible channel:** partnerships with TMS vendors (API access, distribution).

## Open questions

- Which forwarding/TMS software do target customers use, and does it have an API,
  import format, or only a UI? (Determines how data entry integration works.)
- Where does historical sales/carrier-price data live (TMS, Excel, email)?
- Email platforms to support first (Outlook/Microsoft 365, Gmail, other)?
- Languages: Bulgarian and English emails, others (e.g. Romanian, Turkish, German)?
- Level of automation: draft-for-review vs. fully automatic sending?
- What defines "similar" transports (route, distance, cargo type, truck type, season)?
- Pricing model and first pilot customer(s).
- Data protection/GDPR requirements and where data may be hosted.

## Market research: TMS in Bulgaria and Europe (Nov 2026)

No public market-share data exists; this is a list of what shows up, mostly from
vendor sites. Confirm with real forwarders.

**Bulgaria: fragmented, mostly local products**
- Нюдейта (newdata.bg, FOBOS/NORD): says it leads Bulgarian forwarding and customs
  software, 1000+ clients (customs-heavy).
- Сиклам "Спедитор 4" (cyclamsoft.com): software for forwarding offices, incl. documents.
- ssTransport (sst.bg): web-based, for small and mid-size forwarders and carriers.
  **Already advertises AI that fills in data from a заявка**: competitor or partner.
- Isystems (on Microsoft Dynamics), Cargo Manage (cloud), HOGS aiTMS (claims TIMOCOM
  integration), Bisoft; some firms build their own (e.g. Raztrans) or use Excel.
- None publishes an API. Ask each vendor directly.
- Speditor.net: freight exchange run by Speditor NET OOD, Sofia (web, iOS, Mac).

**Europe**
- Forwarder/carrier TMS: Soloplan CarLo (DE, ~1,700–1,800 customers, has a Trans.eu
  interface), WinSped (LIS), Qargo (newer, cloud).
- Shipper-side platforms: Transporeon (Trimble), Alpega (incl. Teleroute), E2open/BluJay,
  Descartes. For forwarders these are a source of incoming loads, not their own TMS.
- Freight exchanges: TIMOCOM (has a partner interface program), Trans.eu (API,
  ~16,000 forwarding companies), Teleroute.

**What it means for us:** no single TMS to integrate with, so stay email-first (works
whatever TMS they use), build the Drive transport folder, and pick TMS integrations
by what pilot customers use. Talk to ssTransport early: they're either the closest
competitor or a partner with distribution.

## Mockup

[`mockups/freight-assistant.html`](../mockups/freight-assistant.html): a clickable
walkthrough of one request (inbox sidebar, drafted offer, заявки to client and
carrier, TMS order). Open it in a browser. All data in it is made up.

## MVP

[`gmail-addon/`](../gmail-addon/): Gmail add-on (Google Apps Script). Reads a
transport request, shows similar past transports from a Google Sheet with sold
price, carrier price and margin, suggests a price, and creates the offer as a
reply draft. Setup steps in its README.

Built so far in the Gmail add-on:
- Offer: read request, similar transports, suggested price, offer reply draft.
- Automatic acknowledgment of new transport requests (fixed template, by name).
- Carriers for the route (Carriers tab) and price request drafts to them.
- Carrier quotes (Quotes tab), from email, Viber or phone.
- Order confirmed: both заявки as PDFs from editable starter templates, email drafts
  to client and carrier, running order numbers, transport folder in Drive, and the
  transport added to the History tab.
- Multi-company: each company sets up its own workspace in the sidebar (sheet with
  History, Carriers, Quotes, Settings tabs; templates; folder) in its own Drive.
  Company settings and the order counter live on its Settings tab, signatures per
  user; colleagues join by sharing the folder and pasting the sheet link. Only the
  API key is shared (Script Properties).
- Branding per company: assistant name (e.g. "Orbit Assistant"), logo and button color,
  edited with the other company settings in the sidebar; icons, colored main buttons,
  collapsible history.
- Saved analyses (Requests tab): reopening an email shows its analysis without a new
  Claude call.
- Sidebar in English or Bulgarian, switched per person with one button (follows the
  Google account language at first).
- More request details (trucks, loading time, consignee, customs, requirements), the
  date rule, multi-truck prices, cargo exclusions / weight assumption settings.
- Template converter (own Word/Docs заявки -> fillable templates) and an order form that
  adapts to each template's fields.
- Carrier and client email conversations saved in the transport folder, with an
  "Update transport folder" button.
- Carrier replies recognized and read as quotes (price, dates, availability), linked to
  their request; personal test mode with simulated carrier replies for demos.
- History dated by delivery date ("delivered 21.09.2026"), newest first.

## To-do

**Waiting on Martin**
- [ ] **Viber test** (decides how "Send via Viber" is built): on the Windows PC with
  Viber Desktop, paste `viber://chat?number=%2B359888123456&draft=Тест%20от%20Freight%20Assistant`
  (a real contact's number) into the browser and report: (a) chat opens with the text
  typed in, (b) chat opens empty, (c) nothing opens. Don't press Send.
- [ ] Re-test the заявки (Prepare -> Create transport orders): drafts, PDFs in the
  transport folder, History row. Also test the acknowledgment, language button, company
  settings and logo in the sidebar, and reopening an analyzed email.
- [ ] Make the demo logo viewable (Drive: Share -> Anyone with the link) for the sidebar.
- [ ] Find the first pilot forwarder. Get their client and carrier заявка templates,
  their email system, their TMS, and whether order numbers should come from the TMS.
- [ ] Share the FIATA knowledge files (attach in the chat, or a Drive folder).
- [ ] Rough monthly price a forwarder would pay (compare with measured Claude cost).
- [ ] Find out which TMS the target forwarders use, and for each: does it have an API
  or a file import (Excel/CSV/XML), and does it run in a browser or as a desktop program?

**Next to build**
- [ ] "Send via Viber" button per carrier (Viber Desktop link with the request
  pre-filled, or open chat + copy text), depending on the Viber test.

**Client templates (each client brings their own заявки)** — converter and adaptive order
form are built; test them with a real client's templates.
- Reference: a real client -> forwarder заявка ("заявка договор": shipper/forwarder header,
  points 1–11 incl. consignee per CMR and customs, demurrage/cancellation terms,
  both signatures). Our starter templates are only a fallback.

**To discuss with each client (onboarding)** — become company settings
- [ ] Missing year in a date: assume the current year; a date already passed this year
  means next year (e.g. "05.01" received in December). Confirm the rule.
- [ ] Missing cargo type: the standard exclusions sentence for offers (e.g. "no ADR,
  temperature-controlled or oversized cargo").
- [ ] Missing weight: the assumed limit, in kg per pallet or kg per loading meter, stated
  in the offer.
- [ ] Their client and carrier заявка templates, and order numbering (running number or
  from their TMS).
- [ ] Payment terms, offer validity, acknowledgment wording, branding.

**Deployment path**
- [ ] Stage 0 (before anyone else uses it): API key on our own server (add-on -> server
  -> Claude, usage per client, switch-off); own Google Cloud project for the add-on
  (name, logo, support email, OAuth consent screen); website with privacy policy and
  terms; GDPR DPA; narrow permissions where possible.
- [ ] Stage 1 (pilot, 2–3 forwarders): versioned deployment from the Cloud project, pilots
  added as OAuth test users (up to 100, "unverified app" warning); each pilot sets up
  their workspace and imports their заявка templates; updates by publishing new versions.
- [ ] Stage 2 (launch, once pilots would pay): Google OAuth verification (website, privacy
  policy, demo video per permission) and the yearly third-party security assessment for
  restricted Gmail scopes (check current requirements and cost); then a public or
  unlisted Google Workspace Marketplace listing (admins can install company-wide).
- Outlook: separate Microsoft AppSource listing and review, later.

**Before selling to clients**
- [ ] Move the Anthropic API key to a small server of ours: the add-on calls our server,
  only the server calls Claude. Never ship the key inside a client's copy of the script.
  The server also tracks usage per client, enforces limits and can switch a client off.
  (Same server as the IMAP mailbox connection.)
- [ ] Move client data (price history, carriers, orders) from Google Sheets into our own
  database on the same server, shared by Gmail, Outlook and IMAP clients. Host in the EU,
  sign a data processing agreement (GDPR) with each client, back it up, and offer an
  Excel export. Pilots can stay on Google Sheets (or Excel in OneDrive for Outlook users).
- [ ] Data security for the database: each client's data fully separated (AI uses only
  their own history); EU hosting; encrypted at rest and in transit; encrypted daily
  backups with tested restores; 2FA for users; staff access limited and logged; store
  only the pricing memory, not whole mailboxes.
- [ ] Contracts: GDPR data processing agreement (lawyer-checked template), subprocessor
  list (hosting, Anthropic), privacy policy, export anytime, deletion within 30 days of
  cancelling, breach notification within 72 hours. Check Anthropic's current API terms
  on training and data retention before promising anything to clients.
- [ ] Narrow the add-on's Google permissions: Drive access only to files the add-on
  created or the user picks (drive.file) instead of the whole Drive; review the
  Gmail and Sheets scopes the same way.
- [ ] Google Workspace Marketplace listing: OAuth verification, and the outside security
  assessment Google requires for broad Gmail/Drive access (budget time and cost).
- [ ] Later: ISO 27001 when bigger clients ask for it.
- [ ] Set a monthly spending limit in console.anthropic.com.
- [ ] Measure real Claude cost per forwarder per month to set the subscription price.

**Later**
- [ ] Freight exchanges (Speditor.net first, then TIMOCOM, Trans.eu):
  - **A. Carriers by destination:** suggest carriers whose profiles list the request's
    destination country, marked as new next to our own carriers.
  - **B. Truck matching:** match the load against posted trucks: free near the loading
    address (real distance), around the loading date, heading towards the destination,
    enough free loading meters (load converted to LDM, e.g. 33 EUR pallets = 13.6 m).
    Rank, explain why, draft the quote request.
  - Data access is the blocker; never scrape against the platform's terms (risks the
    forwarder's account). Ask Speditor.net: (1) API or data partnership? (2) email alerts
    for matching postings (the add-on could read them in Gmail)? (3) do terms allow
    automated/AI-assisted access by a logged-in user? Fallback: forwarder pastes search
    results into the sidebar.
  - Transporeon as a source of incoming requests.
- [ ] Mailbox-level (IMAP) connection for clients not on Gmail/Outlook, saving drafts
  into any mailbox.
- [ ] Outlook add-in.
- [ ] Desktop helper (Electron) only if needed: for a client whose TMS is a desktop program
  with no API/import (local files, folder watching, filling the TMS form), or for
  reliable Viber Desktop use. For other-mailbox clients prefer a web app on our server.
  Costs: separate install and updates, Windows code-signing certificate, more support.
- [ ] White-label copy of the add-on per big customer, if they want their own name and
  icon in Gmail's side panel too (not just inside the sidebar).
- [ ] Create the transport file in the TMS with documents attached, depending on what
  each TMS allows: API (best), file import, browser extension filling the form.
  Avoid automating desktop-only TMS programs.
- [ ] Martin's forgotten idea, when it comes back.
