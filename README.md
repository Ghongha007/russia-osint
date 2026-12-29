# Russia OSINT

Public records, open data, sanctions lists and tools for investigating stories about Russia. Every link was checked on the date shown beside it.

**168 sources. Last full check: 2026-12-29.** 115 loaded for us; 53 could not be reached from our checker and are marked in the table. Many Russian government sites block or drop connections from outside Russia, and some aggregators and research sites block automated checks, so a source marked that way may still work for you, from a browser or from inside the country.

Looking for another country? Pick it on the **[OSINT Globe](https://ghongha007.github.io/osint-globe/)** to find its list, or suggest one.

## How to read the tables

- **Access** says what stands between you and the data: *Open* (nothing), *Free login*, *Captcha* (free, but a captcha on each search), *Paid*, or *Partly paid*.
- **Run by** tells you whose data it is. A Russian government portal, a commercial aggregator, a foreign government's sanctions list and an independent newsroom each have different reasons to be right or wrong.
- **Checked** is the date we last opened the link. Portals move, rename and get blocked often. If the date is old, check the link before relying on it.
- Notes in *italics* are caveats we hit while testing.

## What is deliberately left out

This list covers records about companies, government, courts, public spending, land, the environment, infrastructure, sanctions, the military and transport. It does not include people-search services, phone, passport or vehicle-owner lookups, Telegram "probiv" bots, or anything built on leaked or breached personal data. Those are not open sources, and using them can put both you and the person at risk. The exceptions are clearly marked: archives where newsrooms publish leaked documents after editorial review, such as OCCRP Aleph and the ICIJ Offshore Leaks Database.

## Using these sources well

- **A record shows what was filed, not what is true.** Company filings, declarations and tender documents are claims made by the filer.
- **Archive what you find.** Russian pages change and disappear without notice. Save them to the Wayback Machine or archive.today and keep a dated copy.
- **Names are not unique, and transliterations vary.** Match on a second detail (an INN or OGRN number, an address, a date) before saying two records are the same person or company.
- **Think about safety.** Contacting people in Russia, or working with organisations labelled "foreign agents", "undesirable", "extremist" or "terrorist", can carry legal risks for them and for you. Check the law before you scrape.

## Contents

- [Companies and money](#companies-and-money) (20)
- [Sanctions and export controls](#sanctions-and-export-controls) (14)
- [Courts and law](#courts-and-law) (15)
- [Government, parliament and officials](#government-parliament-and-officials) (8)
- [Tenders and state spending](#tenders-and-state-spending) (9)
- [Land, property and environment](#land-property-and-environment) (11)
- [Maps, satellite and geodata](#maps-satellite-and-geodata) (10)
- [Military and defence (open sources only)](#military-and-defence-open-sources-only) (12)
- [Transport: ships, aircraft, rail](#transport-ships-aircraft-rail) (16)
- [Elections and demographics](#elections-and-demographics) (6)
- [Open data and statistics](#open-data-and-statistics) (8)
- [Media, social platforms and Telegram](#media-social-platforms-and-telegram) (8)
- [Investigative outlets and databases](#investigative-outlets-and-databases) (14)
- [Archives and history of pages](#archives-and-history-of-pages) (8)
- [Language and research tools](#language-and-research-tools) (9)

## Companies and money

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Accounting Statements Register (GIR BO)](https://bo.nalog.gov.ru/) | Download annual balance sheets and profit-and-loss statements filed by Russian companies since 2019. *bo.nalog.ru now redirects to bo.nalog.gov.ru. Some firms are allowed to withhold reports since 2022.* | Open | Federal Tax Service (FNS) | 2026-11-19 |
| [Bank of Russia credit institution directory](https://www.cbr.ru/banking_sector/credit/) | Check a bank's licence status, owners, branches and the date and reason for any licence withdrawal. | Open | Bank of Russia | 2026-11-19 |
| [Bankruptcy register (EFRSB)](https://bankrot.fedresurs.ru/) | Search bankruptcy cases, trustee reports, creditor meetings and asset auctions by debtor name or INN. *Returned 401 to our checker; open from a browser. URL confirmed by a Wayback Machine capture (June 2025).* | Open | Interfax for the Ministry of Economic Development | 2026-11-19 (not reachable from our checker) |
| [Checko](https://checko.ru/) | See founders, related firms, court cases, state contracts, inspections and financials for a company in one profile. *Returned 403 or a bot check to our checker; opens in a normal browser. Aggregator citing FNS, Fedresurs, zakupki and arbitration court data.* | Partly paid | Checko (private company) | 2026-11-19 (not reachable from our checker) |
| [Corporate disclosure server (e-disclosure.ru)](https://www.e-disclosure.ru/) | Read mandatory disclosures by issuers of securities, including annual reports, affiliate lists and material facts. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026). Since 2022 many issuers may withhold sensitive data under government decree.* | Open | Interfax | 2026-11-19 (not reachable from our checker) |
| [Federal Antimonopoly Service (FAS)](https://fas.gov.ru/) | Read antimonopoly decisions, merger approvals, cartel cases and procurement complaints involving Russian and foreign companies. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (July 2024).* | Open | Federal Antimonopoly Service | 2026-11-19 (not reachable from our checker) |
| [Federal Bailiffs enforcement database (FSSP)](https://fssp.gov.ru/iss/ip) | Check whether a company has open enforcement proceedings for unpaid debts, fines or court awards. *Use for companies; searching private individuals is outside this list's scope.* | Captcha | Federal Bailiffs Service (FSSP) | 2026-11-19 |
| [Federal Customs Service trade statistics](https://customs.gov.ru/statistic) | Find headline foreign-trade figures published by the customs service. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (July 2022). Detailed commodity and partner-country data has been restricted since 2022; use mirror statistics instead.* | Open | Federal Customs Service (FTS) | 2026-11-19 (not reachable from our checker) |
| [Fedresurs (Unified Federal Register of Facts about Legal Entities)](https://fedresurs.ru/) | Find company notices on reorganisation, liquidation, net assets, leasing and pledges. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (June 2025).* | Open | Interfax for the Ministry of Economic Development | 2026-11-19 (not reachable from our checker) |
| [KontragentPro](https://kontragentpro.ru/) | See a Russian company's registration data, financial statements since 2011, bankruptcy notices, enforcement proceedings, state contracts and inspections on one page, with the source named for each block. *Opens from outside Russia without a VPN. In Russian. Aggregator: check key facts against the FNS original.* | Open | KontragentPro (private) | 2026-12-29 |
| [Kontur.Focus](https://focus.kontur.ru/) | Check companies and their affiliations, arbitration cases, liens and enforcement proceedings, with a visual links map. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (August 2026). Free trial available.* | Paid | SKB Kontur | 2026-11-19 (not reachable from our checker) |
| [List-org](https://www.list-org.com/) | Look up companies, their founders, directors and financial statements, with search by director or founder name. *Returned 403 or a bot check to our checker; opens in a normal browser. Aggregator built on FNS and Rosstat data.* | Partly paid | List-org (private) | 2026-11-19 (not reachable from our checker) |
| [Ministry of Justice NGO register](https://unro.minjust.ru/) | Search registered non-profits, including foundations and religious organisations, and their filed reports. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2024).* | Open | Ministry of Justice | 2026-11-19 (not reachable from our checker) |
| [Moscow Exchange (MOEX)](https://www.moex.com/) | Find listed securities, trading data and links to issuer disclosures for companies traded in Moscow. *Detailed historical data is paid.* | Open | Moscow Exchange | 2026-11-19 |
| [Register of Notices of Pledges of Movable Property](https://www.reestr-zalogov.ru/) | Check whether a company's equipment, vehicles or other movable assets are pledged to a lender. | Open | Federal Notary Chamber | 2026-11-19 |
| [Rusprofile](https://www.rusprofile.ru/) | Search companies by name, INN or person and see ownership links, financials, court cases and contracts compiled from EGRUL, GIR BO and other official registers. *Returned 403 or a bot check to our checker; opens in a normal browser. Aggregator: check key facts against the FNS original.* | Partly paid | Rusprofile (private company) | 2026-11-19 (not reachable from our checker) |
| [Saby (formerly SBIS) counterparty check](https://saby.ru/profile) | Check a company's registration data, financials, court cases and tenders, with a reliability rating. *sbis.ru/contragents now redirects to saby.ru after a rebrand. Aggregator; full reports are paid.* | Partly paid | Tensor | 2026-11-19 |
| [Spark-Interfax](https://spark-interfax.ru/) | Trace ownership chains, affiliations, financial histories and risk flags for Russian companies, the tool most used by banks and investigators. *Subscription only; some newsrooms and universities have institutional access.* | Paid | Interfax | 2026-11-19 |
| [Transparent Business (Prozrachny Biznes)](https://pb.nalog.ru/) | See a company's links to other firms through shared directors, founders and addresses, plus tax arrears, headcount, tax regime and mass-registration address flags. *The old service.nalog.ru address-check tool now redirects here.* | Open | Federal Tax Service (FNS) | 2026-11-19 |
| [Unified State Register of Legal Entities (EGRUL/EGRIP)](https://egrul.nalog.ru/index.html) | Search any Russian company or sole trader by name, INN or OGRN and download a free official extract with founders, director, address and registration history. *Captcha after a few searches. Founders and directors who are private individuals are shown by name but without personal details.* | Captcha | Federal Tax Service (FNS) | 2026-11-19 |

## Sanctions and export controls

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [BIS Entity List](https://www.bis.gov/regulations/ear/part-744/supplement-no-4-to-part-744-entity-list) | Check whether a company is on the US Commerce Department's Entity List, which restricts exports to it. *bis.gov/entity-list now redirects into the regulations; this is the list itself.* | Open | US Bureau of Industry and Security | 2026-11-19 |
| [Canada Consolidated Autonomous Sanctions List](https://www.international.gc.ca/world-monde/international_relations-relations_internationales/sanctions/consolidated-consolide.aspx?lang=eng) | Check Canadian sanctions on Russian persons and entities and download the list. | Open | Global Affairs Canada | 2026-11-19 |
| [Consolidated Screening List](https://www.trade.gov/consolidated-screening-list) | Search several US export-control and sanctions lists at once by company or person name. | Open | US International Trade Administration | 2026-11-19 |
| [CREA Russia Fossil Tracker](https://www.russiafossiltracker.com/) | Track Russian fossil fuel export shipments and estimated revenues by buyer country, based on ship tracking. | Open | Centre for Research on Energy and Clean Air (CREA) | 2026-11-19 |
| [EU consolidated financial sanctions list](https://data.europa.eu/data/datasets/consolidated-list-of-persons-groups-and-entities-subject-to-eu-financial-sanctions) | Download the full EU list of sanctioned persons and entities in machine-readable form. | Open | European Commission | 2026-11-19 |
| [EU Sanctions Map](https://www.sanctionsmap.eu/) | See which EU sanctions regimes apply to Russia and browse the listed persons, entities and measures. | Open | European Commission / Council of the EU | 2026-11-19 |
| [LeaveRussia](https://leave-russia.org/) | Check whether a given foreign company still operates in Russia, with sources for each status. | Open | KSE Institute (Kyiv School of Economics) | 2026-11-19 |
| [OFAC Sanctions List Search](https://sanctionssearch.ofac.treas.gov/) | Check whether a person, company, ship or aircraft is on US Treasury sanctions lists, with programme and identifiers. | Open | US Treasury, Office of Foreign Assets Control | 2026-11-19 |
| [OpenSanctions](https://www.opensanctions.org/) | Search a combined database of sanctions lists, politically exposed persons and related companies from dozens of countries. *Free for non-commercial use; bulk commercial use is licensed.* | Partly paid | OpenSanctions Datatech | 2026-11-19 |
| [Swiss sanctions search (SESAM)](https://www.sesam.search.admin.ch/) | Search Switzerland's sanctions lists, including the measures linked to Russia and Ukraine. | Open | State Secretariat for Economic Affairs (SECO) | 2026-11-19 |
| [UK Sanctions List](https://www.gov.uk/government/publications/the-uk-sanctions-list) | Download the UK sanctions list, including the Russia regime, with a statement of reasons for each designation. | Open | UK Foreign, Commonwealth and Development Office | 2026-11-19 |
| [UN Comtrade](https://comtradeplus.un.org/) | Download partner countries' reported trade with Russia (mirror statistics), useful where Russian data is withheld. *Basic queries work without an account; larger downloads need a free login.* | Free login | United Nations Statistics Division | 2026-11-19 |
| [War & Sanctions](https://war-sanctions.gur.gov.ua/en) | Look up Russian officials, companies, propagandists, ships and weapons components, with sanctions status in each country. *The old NACP address (sanctions.nazk.gov.ua) timed out; the portal now runs on the HUR domain. Run by a party to the war; check claims against primary sources.* | Open | Defence Intelligence of Ukraine (HUR) | 2026-11-19 |
| [War & Sanctions: foreign components in weapons](https://war-sanctions.gur.gov.ua/en/components) | See foreign-made components found in Russian weapons recovered in Ukraine, with manufacturers and part numbers. *Run by a party to the war.* | Open | Defence Intelligence of Ukraine (HUR) | 2026-11-19 |

## Courts and law

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Arbitration case files (kad.arbitr.ru)](https://kad.arbitr.ru/) | Search commercial court cases by company name, INN or case number and read filings and rulings, including bankruptcy cases. *Searches often trigger a captcha; scripts are blocked.* | Captcha | Arbitration courts of Russia | 2026-11-19 |
| [ConsultantPlus](https://www.consultant.ru/) | Read consolidated versions of Russian laws, codes and regulations with amendment history. *Codes and main laws are free online; the full database is paid.* | Partly paid | ConsultantPlus | 2026-11-19 |
| [Courts of general jurisdiction portal (sudrf.ru)](https://sudrf.ru/) | Find any district, regional or military court's website, where case cards, hearing schedules and rulings are posted. | Open | Judicial Department at the Supreme Court | 2026-11-19 |
| [Federal list of extremist materials](https://minjust.gov.ru/ru/extremist-materials/) | Search the list of books, videos and posts banned by courts as extremist. | Open | Ministry of Justice | 2026-11-19 |
| [Federal portal of draft regulations (regulation.gov.ru)](https://regulation.gov.ru/) | Read draft government regulations, their explanatory notes and public comments before adoption. | Open | Ministry of Economic Development | 2026-11-19 |
| [GAS Pravosudie case-law search](https://bsr.sudrf.ru/bigs/portal.html) | Search rulings from Russian courts of general jurisdiction by text, party, case number or court. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (February 2024). Names of private individuals are usually anonymised.* | Open | Judicial Department at the Supreme Court | 2026-11-19 (not reachable from our checker) |
| [List of undesirable organisations](https://minjust.gov.ru/ru/pages/perechen-inostrannyh-i-mezhdunarodnyh-organizacij-deyatelnost-kotoryh-priznana-nezhelatelnoj-na-territorii-rossijskoj-federacii/) | Check which foreign and international organisations, including many media outlets, have been declared undesirable. *The old document link (minjust.gov.ru/ru/documents/7756/) now returns 404.* | Open | Ministry of Justice | 2026-11-19 |
| [Memorial political prisoners list](https://memopzk.org/) | Read case profiles of people the project considers political prisoners in Russia. *Russia's Supreme Court declared Memorial an extremist organisation in April 2026.* | Open | Memorial (Support for Political Prisoners project) | 2026-11-19 |
| [Moscow courts portal (mos-gorsud.ru)](https://mos-gorsud.ru/) | Search cases in Moscow's district courts and the Moscow City Court, with hearing dates and some rulings. | Open | Moscow City Court | 2026-11-19 |
| [Official legal information portal (pravo.gov.ru)](http://pravo.gov.ru/) | Search official texts of federal laws, decrees and their amendments. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026).* | Open | Federal Protective Service (FSO) | 2026-11-19 (not reachable from our checker) |
| [Official publication of legal acts](http://publication.pravo.gov.ru/) | Find the official first publication of federal and regional laws, presidential decrees and government resolutions by date. | Open | Federal Protective Service (FSO) | 2026-11-19 |
| [OVD-Info data](https://data.ovd.info/) | Find data on politically motivated prosecutions, protest detentions and repressive laws. *data.ovdinfo.org now redirects to data.ovd.info. Designated a foreign agent, and listed by Rosfinmonitoring as an extremist organisation (June 2026) as part of Memorial.* | Open | OVD-Info | 2026-11-19 |
| [Register of foreign agents](https://minjust.gov.ru/ru/pages/reestr-inostryannykh-agentov/) | Download the current register of people and organisations designated as foreign agents, with dates of designation. *The old document link (minjust.gov.ru/ru/documents/7755/) now returns 404.* | Open | Ministry of Justice | 2026-11-19 |
| [Rosfinmonitoring list of extremists and terrorists](https://www.fedsfm.ru/documents/terrorists-catalog-portal-act) | Check who has been added to the financial-monitoring list of alleged extremists and terrorists, which restricts their bank accounts. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2026). Includes many people listed over political activity.* | Open | Federal Financial Monitoring Service (Rosfinmonitoring) | 2026-11-19 (not reachable from our checker) |
| [Supreme Court of Russia](https://www.vsrf.ru/) | Read Supreme Court rulings, case reviews and plenum resolutions, and track cases before it. | Open | Supreme Court of Russia | 2026-11-19 |

## Government, parliament and officials

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Accounts Chamber (Schetnaya Palata)](https://ach.gov.ru/) | Read federal audit reports on spending by ministries, state programmes and state companies. *Foreign visitors are redirected to the English version; switch to Russian for full reports.* | Open | Accounts Chamber of Russia | 2026-11-19 |
| [Declarator](https://declarator.org/) | Search income and property declarations of Russian officials and deputies from 2009, structured so years and people can be compared. *Publication of declarations was suspended from 2022, so recent data is sparse.* | Open | Declarator project | 2026-11-19 |
| [Federation Council](http://council.gov.ru/) | Find senators, their regions, committee work and session transcripts of the upper house. | Open | Federation Council | 2026-11-19 |
| [Government of Russia (government.ru)](http://government.ru/) | Read government resolutions, orders, meeting transcripts and ministers' biographies. | Open | Government of the Russian Federation | 2026-11-19 |
| [Kremlin (kremlin.ru)](http://kremlin.ru/) | Read presidential decrees, speeches, meeting transcripts and appointments, with a searchable archive. | Open | Presidential Executive Office | 2026-11-19 |
| [State Duma](http://duma.gov.ru/) | Find deputies' profiles, committee membership and transcripts of plenary sessions. | Open | State Duma | 2026-11-19 |
| [State Duma legislation system (SOZD)](https://sozd.duma.gov.ru/) | Track every bill in the State Duma with its authors, text versions, readings and votes. *Timed out from outside Russia; open from a browser. Long-standing official address; last Wayback Machine capture is from 2022.* | Open | State Duma | 2026-11-19 (not reachable from our checker) |
| [State Duma voting results](http://vote.duma.gov.ru/) | See how each deputy and faction voted on each Duma bill and resolution. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2024).* | Open | State Duma | 2026-11-19 (not reachable from our checker) |

## Tenders and state spending

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Clearspending (Goszatraty)](https://clearspending.ru/) | Search and compare state contracts by customer, supplier and region in an interface built on zakupki data. *Updates have been irregular; check dates.* | Open | Infoculture | 2026-11-19 |
| [Electronic budget (budget.gov.ru)](https://budget.gov.ru/) | Find federal budget figures, subsidies, state programmes and national project spending. *Timed out from outside Russia; last Wayback Machine capture is from 2022. Defence and security spending is largely classified.* | Open | Ministry of Finance | 2026-11-19 (not reachable from our checker) |
| [Federal Treasury budget execution reports](https://roskazna.gov.ru/ispolnenie-byudzhetov/) | Download monthly reports on federal and consolidated regional budget execution. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (June 2026).* | Open | Federal Treasury | 2026-11-19 (not reachable from our checker) |
| [GIS Torgi (state property auctions)](https://torgi.gov.ru/new/public) | Find auctions of state and municipal property, land plots, leases and confiscated assets. *Timed out from outside Russia; address confirmed by a 2025 Rosimushchestvo document.* | Open | Federal Treasury | 2026-11-19 (not reachable from our checker) |
| [Ministry of Finance federal budget data](https://minfin.gov.ru/ru/statistics/fedbud/) | Download monthly federal budget execution figures, including oil and gas revenue. | Open | Ministry of Finance | 2026-11-19 |
| [Presidential Grants Fund](https://xn--80afcdbalict6afooklqi5o.xn--p1ai/) | Search grants given to non-profits, with recipient, project and amount. *Address is президентскиегранты.рф.* | Open | Presidential Grants Fund | 2026-11-19 |
| [Rosimushchestvo](https://rosim.gov.ru/) | Read decisions on federal property, privatisation plans and assets seized or placed under temporary state management. | Open | Federal Agency for State Property Management | 2026-11-19 |
| [Sberbank-AST](https://www.sberbank-ast.ru/) | Find procedures run on one of the main electronic trading platforms for state and corporate tenders. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (July 2025).* | Open | Sberbank-AST | 2026-11-19 (not reachable from our checker) |
| [Unified Procurement Information System (zakupki.gov.ru)](https://zakupki.gov.ru/) | Search federal, regional and municipal tenders, contracts, suppliers and contract execution, plus procurement by state companies under law 223-FZ. *Timed out from outside Russia; open from a browser. Official address; Wayback Machine capture of the search page (May 2026). Defence and some state-company purchases are hidden.* | Open | Federal Treasury | 2026-11-19 (not reachable from our checker) |

## Land, property and environment

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Avialesookhrana](https://aviales.ru/) | Read official forest fire figures and maps from the federal aerial forest protection service. | Open | Avialesookhrana | 2026-11-19 |
| [GIS ZhKKh](https://dom.gosuslugi.ru/) | Search building management companies, utility tariffs and housing stock data. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2024).* | Open | Ministry of Construction / Ministry of Digital Development | 2026-11-19 (not reachable from our checker) |
| [Global Energy Monitor wiki](https://www.gem.wiki/) | Find profiles of Russian power plants, pipelines, coal mines, oil and gas fields and LNG terminals, with owners and sources. *Returned 403 or a bot check to our checker; opens in a normal browser.* | Open | Global Energy Monitor | 2026-11-19 (not reachable from our checker) |
| [Global Nature Watch (formerly Global Forest Watch)](https://globalnaturewatch.org/) | Map tree-cover loss and fires in Russian forests over time from satellite data. *globalforestwatch.org now redirects here.* | Open | World Resources Institute | 2026-11-19 |
| [Hydrometcentre of Russia (Meteoinfo)](https://meteoinfo.ru/) | Get official weather, warnings and climate data for Russian regions. | Open | Roshydromet | 2026-11-19 |
| [Public cadastral map (NSPD)](https://nspd.gov.ru/map) | Find land plots and buildings on a map with cadastral number, area, land category, permitted use and cadastral value. *Timed out from outside Russia. Replaced pkk.rosreestr.ru; address confirmed by regional government notices. Owners are not shown.* | Open | Rosreestr / Roskadastr | 2026-11-19 (not reachable from our checker) |
| [Reforma ZhKKh](https://www.reformagkh.ru/) | Look up apartment buildings, their managing companies, condition, repair plans and emergency status. *Returned 403 to our checker; open from a browser. Last Wayback Machine capture is from 2023.* | Open | Fund for Territorial Development (formerly the Housing and Utilities Reform Fund) | 2026-11-19 (not reachable from our checker) |
| [Rosnedra](https://rosnedra.gov.ru/) | Find subsoil licensing decisions and auctions for oil, gas and mineral deposits. | Open | Federal Agency for Subsoil Use | 2026-11-19 |
| [Rosprirodnadzor](https://rpn.gov.ru/) | Find environmental inspection results, fines, permits and registers of polluting facilities. | Open | Federal Service for Supervision of Natural Resources | 2026-11-19 |
| [Rosreestr](https://rosreestr.gov.ru/) | Order an official extract from the Unified State Register of Real Estate (EGRN) on a property or land plot. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2024). Since 2023 extracts omit owner names unless the owner consents.* | Paid | Rosreestr | 2026-11-19 (not reachable from our checker) |
| [Rostekhnadzor](https://www.gosnadzor.ru/) | Read accident reports, inspection results and registers of hazardous industrial facilities. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026).* | Open | Federal Environmental, Industrial and Nuclear Supervision Service | 2026-11-19 (not reachable from our checker) |

## Maps, satellite and geodata

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [2GIS](https://2gis.ru/) | Find businesses, building entrances and organisations in Russian cities, with company listings and opening hours. | Open | 2GIS | 2026-11-19 |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu/) | View and download free Sentinel-1 radar and Sentinel-2 optical imagery of any place, every few days. *Free login for downloads and time-lapses.* | Open | European Space Agency / European Commission | 2026-11-19 |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/map/) | Map active fires and thermal hotspots from MODIS and VIIRS, often used to confirm strikes on refineries and depots. | Open | NASA | 2026-11-19 |
| [NASA Worldview](https://worldview.earthdata.nasa.gov/) | Browse daily global satellite imagery back to 2000 to see smoke, floods, oil spills and ice. | Open | NASA | 2026-11-19 |
| [Overpass Turbo](https://overpass-turbo.eu/) | Query OpenStreetMap for specific features, such as every fuel depot or substation in a region. | Open | Martin Raifer / OSM community | 2026-11-19 |
| [Planet Explorer](https://www.planet.com/explorer/) | Browse near-daily commercial satellite imagery of Russian sites. *Some free access through research and journalism programmes.* | Paid | Planet Labs | 2026-11-19 |
| [Retromap](https://retromap.ru/) | Compare old maps and aerial photographs of Russian cities with today's map. | Open | Retromap (private) | 2026-11-19 |
| [Soar Atlas](https://soaratlas.com/) | Browse community-uploaded maps and satellite images, including historical and commercial imagery of Russian sites. *soar.earth now redirects to soaratlas.com.* | Partly paid | Soar | 2026-11-19 |
| [Wikimapia](https://wikimapia.org/) | Find user-tagged buildings and sites across Russia, including many military and industrial objects labelled by locals. *Crowd-sourced; verify labels.* | Open | Wikimapia (private) | 2026-11-19 |
| [Yandex Maps](https://yandex.ru/maps/) | View detailed maps, street panoramas, business listings and satellite imagery of Russian towns, often more detailed than Google inside Russia. *Foreign visitors are redirected to yandex.com/maps.* | Open | Yandex | 2026-11-19 |

## Military and defence (open sources only)

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Conflict Intelligence Team (CIT)](https://citeam.org/) | Read open-source analysis of Russian military movements, mobilisation and losses. *Declared undesirable in Russia (2023).* | Open | Conflict Intelligence Team | 2026-11-19 |
| [DeepStateMap](https://deepstatemap.live/) | See a frequently updated map of the front line in Ukraine. *Ukrainian project; compare with other maps.* | Open | DeepState (Ukrainian volunteer project) | 2026-11-19 |
| [GeoConfirmed](https://geoconfirmed.org/) | See geolocated videos and images from the war plotted on a map, with sources. | Open | GeoConfirmed volunteers | 2026-11-19 |
| [ISW campaign assessments](https://www.understandingwar.org/backgrounder/russian-offensive-campaign-assessments) | Read daily assessments of Russia's war with maps of claimed and assessed territorial control. *Returned 403 or a bot check to our checker; opens in a normal browser. The daily assessments are also published on criticalthreats.org (AEI's Critical Threats Project).* | Open | Institute for the Study of War | 2026-11-19 (not reachable from our checker) |
| [Mediazona and BBC Russian count of military deaths](https://zona.media/casualties) | See a name-by-name count of Russian military deaths in the war against Ukraine, verified from obituaries and public posts. *Designated a foreign agent in Russia.* | Open | Mediazona with BBC News Russian | 2026-11-19 |
| [Military court search (sudrf.ru)](https://sudrf.ru/index.php?id=300&searchtype=sp) | Find garrison and district military courts to search cases of desertion, refusal to fight and contract disputes. *Some military courts have hidden case cards or defendants' names since 2023.* | Open | Judicial Department at the Supreme Court | 2026-11-19 |
| [Ministry of Defence of Russia](https://mil.ru/) | Read official statements, appointments, daily briefings and the military encyclopaedia. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (June 2026).* | Open | Ministry of Defence of Russia | 2026-11-19 (not reachable from our checker) |
| [Oryx: Russian equipment losses](https://www.oryxspioenkop.com/2022/02/attack-on-europe-documenting-equipment.html) | Check photo-verified losses of Russian military equipment in Ukraine, item by item, with links to the image evidence. *Counts only losses with visual evidence, so true totals are higher.* | Open | Oryx | 2026-11-19 |
| [Rosoboronexport](http://roe.ru/) | Read the state arms exporter's product catalogue and announcements. | Open | Rosoboronexport | 2026-11-19 |
| [Rostec](https://rostec.ru/) | Read news and annual reports of the state defence and technology conglomerate and its holdings. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2026).* | Open | Rostec | 2026-11-19 (not reachable from our checker) |
| [SIPRI Arms Transfers Database](https://www.sipri.org/databases/armstransfers) | Look up Russian arms exports and imports by recipient, weapon type and year since 1950. | Open | Stockholm International Peace Research Institute | 2026-11-19 |
| [SIPRI Military Expenditure Database](https://www.sipri.org/databases/milex) | Compare Russian military spending over time with other countries. | Open | Stockholm International Peace Research Institute | 2026-11-19 |

## Transport: ships, aircraft, rail

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [ADS-B Exchange](https://globe.adsbexchange.com/) | Track aircraft live and replay past flights without the filtering of military or blocked aircraft used by commercial trackers. *Few receivers inside Russia.* | Open | ADS-B Exchange (JETNET) | 2026-11-19 |
| [Association of Commercial Sea Ports](https://www.morport.com/) | Find cargo turnover figures for Russian seaports. *Publication of some figures was suspended after 2022.* | Open | Association of Commercial Sea Ports | 2026-11-19 |
| [Equasis](https://www.equasis.org/) | Look up a ship's owner, manager, flag history, classification and inspection record by IMO number or name. | Free login | Equasis (EMSA and maritime administrations) | 2026-11-19 |
| [Flightradar24](https://www.flightradar24.com/) | Track aircraft live and replay past flights, including government and business jets. *Some aircraft are hidden; long history is paid.* | Partly paid | Flightradar24 AB | 2026-11-19 |
| [Global Fishing Watch map](https://globalfishingwatch.org/map) | View AIS vessel tracks and detect vessels by satellite radar even when AIS is off. *Free login for some layers and downloads.* | Open | Global Fishing Watch | 2026-11-19 |
| [Interstate Aviation Committee (MAK)](https://mak-iac.org/) | Read investigation reports on air accidents in Russia and other CIS countries. | Open | Interstate Aviation Committee | 2026-11-19 |
| [MarineTraffic](https://www.marinetraffic.com/) | Track ships live by AIS, including tankers leaving Russian ports, and see recent port calls. *History is paid. Many shadow-fleet tankers switch off or spoof AIS.* | Partly paid | MarineTraffic (Kpler) | 2026-11-19 |
| [Northern Sea Route Administration](https://nsr.rosatom.ru/) | See permits issued to sail the Northern Sea Route and Arctic shipping information. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (March 2026).* | Open | Glavsevmorput (Rosatom) | 2026-11-19 (not reachable from our checker) |
| [OpenRailwayMap](https://www.openrailwaymap.org/) | See Russia's railway network on a map, including lines, stations, sidings and electrification. | Open | OpenRailwayMap community | 2026-11-19 |
| [Rosaviatsia](https://favt.gov.ru/) | Find airline certificates, the airport register, traffic statistics and the state register of civil aircraft. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026).* | Open | Federal Air Transport Agency | 2026-11-19 (not reachable from our checker) |
| [Rosmorrechflot](https://morflot.gov.ru/) | Find official data on Russian seaports, harbour masters and shipping regulations. *Returned 403 to our checker; open from a browser. Last Wayback Machine capture is from 2022.* | Open | Federal Agency for Maritime and River Transport | 2026-11-19 (not reachable from our checker) |
| [Russian Classification Society (formerly Russian River Register)](https://rfclass.ru/) | Look up river, lake and coastal vessels classed by the society. *rivreg.ru now redirects to rfclass.ru.* | Open | Russian Classification Society | 2026-11-19 |
| [Russian Maritime Register of Shipping (RS) register book](https://lk.rs-class.org/regbook/regbookVessel) | Look up ships classed by Russia's main classification society, with IMO number, owner and class status. | Open | Russian Maritime Register of Shipping | 2026-11-19 |
| [Russian Railways (RZD)](https://www.rzd.ru/) | Find timetables, freight information and annual reports of Russian Railways. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (May 2025).* | Open | Russian Railways | 2026-11-19 (not reachable from our checker) |
| [RussianPlanes.net](https://russianplanes.net/) | Find photos and histories of Russian civil and military aircraft by registration or serial number. | Open | RussianPlanes.net (enthusiast site) | 2026-11-19 |
| [War & Sanctions: shadow fleet vessels](https://war-sanctions.gur.gov.ua/en/transport/ships) | Look up tankers and cargo ships linked to Russian oil exports or military cargo, with IMO numbers, owners, flags and sanctions. *Run by a party to the war; check against Equasis and sanctions lists.* | Open | Defence Intelligence of Ukraine (HUR) | 2026-11-19 |

## Elections and demographics

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [2021 population census results](https://rosstat.gov.ru/vpn_popul) | Download census results by region, age, ethnicity and language. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (July 2023).* | Open | Rosstat | 2026-11-19 (not reachable from our checker) |
| [Central Election Commission (cikrf.ru)](http://cikrf.ru/) | Read election commission decisions, party finance reports and the election calendar. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (December 2023).* | Open | Central Election Commission of Russia | 2026-11-19 (not reachable from our checker) |
| [Central Election Commission results (izbirkom.ru)](http://www.izbirkom.ru/) | Find official election and referendum results down to polling-station level, and candidate lists. *Timed out from outside Russia. Long-standing official address, but the Wayback Machine has no recent capture; results also appear under vybory.izbirkom.ru.* | Open | Central Election Commission of Russia | 2026-11-19 (not reachable from our checker) |
| [Electoral Graphics](https://electoral.graphics/) | Explore polling-station data and statistical analysis of anomalies in Russian elections. | Open | Independent electoral statisticians | 2026-11-19 |
| [Golos](https://golosinfo.org/) | Read the archive of election observation reports, maps of violations and analysis of Russian elections. *The movement stopped work in July 2025 and the site remains as an archive. Designated a foreign agent; an "International movement Golos" was declared undesirable in July 2026.* | Open | Golos movement | 2026-11-19 |
| [Rosstat demography](https://rosstat.gov.ru/folder/12781) | Download population, births, deaths and migration figures by region. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026). Monthly births, deaths and migration figures stopped being published in 2025; only year-to-date totals remain.* | Open | Rosstat | 2026-11-19 (not reachable from our checker) |

## Open data and statistics

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Bank of Russia statistics](https://www.cbr.ru/statistics/) | Download data on exchange rates, banking, balance of payments and the money supply. | Open | Bank of Russia | 2026-11-19 |
| [EMISS (Fedstat)](https://www.fedstat.ru/) | Build tables from thousands of official indicators by region and year. *Returned 403 to our checker; open from a browser. URL confirmed by a Wayback Machine capture (December 2025).* | Open | Rosstat | 2026-11-19 (not reachable from our checker) |
| [FNS open data](https://www.nalog.gov.ru/opendata/) | Download bulk datasets on companies' tax regimes, headcount, revenue, tax arrears and taxes paid. | Open | Federal Tax Service (FNS) | 2026-11-19 |
| [Hub of Data](https://hubofdata.ru/) | Find datasets about Russia collected and archived by the open-data community. *Showed a bot check to our checker; opens in a browser.* | Open | Infoculture | 2026-11-19 (not reachable from our checker) |
| [Ministry of Energy](https://minenergo.gov.ru/) | Find energy production statistics and regulations. | Open | Ministry of Energy of Russia | 2026-11-19 |
| [Moscow open data portal](https://data.mos.ru/) | Download Moscow city datasets on organisations, construction, transport, permits and facilities. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026).* | Open | Moscow City Government | 2026-11-19 (not reachable from our checker) |
| [Municipal statistics database](https://rosstat.gov.ru/storage/mediabank/Munst.htm) | Get statistics for individual municipalities across Russia. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (October 2026).* | Open | Rosstat | 2026-11-19 (not reachable from our checker) |
| [Rosstat](https://rosstat.gov.ru/) | Download official statistics on the economy, prices, wages, industry and regions. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (November 2026).* | Open | Federal State Statistics Service (Rosstat) | 2026-11-19 (not reachable from our checker) |

## Media, social platforms and Telegram

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [East View (Universal Database)](https://www.eastview.com/) | Search full-text archives of Russian newspapers, magazines and regional press. *Often available through university libraries.* | Paid | East View Information Services | 2026-11-19 |
| [Media Cloud](https://search.mediacloud.org/) | Search and count stories across Russian-language online media collections over time. | Free login | Media Cloud consortium | 2026-11-19 |
| [Medialogia ratings](https://www.mlg.ru/ratings/) | See monthly rankings of the most cited Russian media outlets and Telegram channels. | Open | Medialogia | 2026-11-19 |
| [Roskomnadzor blocked sites register](https://blocklist.rkn.gov.ru/) | Check whether a website or IP address is blocked in Russia and on whose decision. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (August 2024).* | Captcha | Roskomnadzor | 2026-11-19 (not reachable from our checker) |
| [Roskomnadzor media register](https://rkn.gov.ru/mass-communications/reestr/media/) | Check whether an outlet is registered as mass media, with its founder and registration number. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (March 2024).* | Open | Roskomnadzor | 2026-11-19 (not reachable from our checker) |
| [Telemetr](https://telemetr.io/) | Analyse Telegram channels' audience, views, advertising and mentions. *Timed out to our checker; URL confirmed by a Wayback Machine capture (November 2026).* | Partly paid | Telemetr (private) | 2026-11-19 (not reachable from our checker) |
| [TGStat](https://tgstat.ru/) | Find Telegram channels by topic, search public posts and see subscriber growth, reach, mentions and citations. *Returned 403 or a bot check to our checker; opens in a normal browser. Post search needs a free login.* | Partly paid | TGStat (private) | 2026-11-19 (not reachable from our checker) |
| [VK](https://vk.com/) | Search public pages, groups and posts on Russia's largest social network. *Much content needs a login, which requires a phone number.* | Free login | VK | 2026-11-19 |

## Investigative outlets and databases

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Agentstvo](https://www.agents.media/) | Read investigative and data reporting on officials, business and the war. *Designated a foreign agent in Russia.* | Open | Agentstvo | 2026-11-19 |
| [Anti-Corruption Foundation (FBK/ACF)](https://acf.international/) | Read investigations into officials' undeclared property and wealth. *Returned 403 or a bot check to our checker; opens in a normal browser. Declared extremist in Russia (2021); its US entity, ACF Inc., was declared a terrorist organisation (November 2025).* | Open | Anti-Corruption Foundation | 2026-11-19 (not reachable from our checker) |
| [Bellingcat](https://www.bellingcat.com/) | Read open-source investigations into Russia, with guides to the methods used. *Declared undesirable in Russia.* | Open | Bellingcat | 2026-11-19 |
| [Dossier Center](https://dossier.center/) | Read investigations into people around the Kremlin, the security services and state companies, often with source documents. *Founded by Mikhail Khodorkovsky. Designated a foreign agent in Russia.* | Open | Dossier Center | 2026-11-19 |
| [Forbes Russia ratings](https://www.forbes.ru/rating) | Read lists of Russia's richest people, largest private companies and biggest state contractors. *Showed a captcha to our checker; opens in a browser.* | Open | Forbes Russia | 2026-11-19 (not reachable from our checker) |
| [ICIJ Offshore Leaks Database](https://offshoreleaks.icij.org/) | Search offshore companies and their officers, including Russians, from the Panama, Paradise and Pandora Papers. *Built from leaked records; a name match is not proof of wrongdoing.* | Open | International Consortium of Investigative Journalists | 2026-11-19 |
| [iStories (Vazhnye istorii)](https://istories.media/) | Read investigations into officials, corruption and the war, often with data methods explained. *Declared undesirable in Russia.* | Open | Important Stories | 2026-11-19 |
| [Mediazona](https://zona.media/) | Read reporting on Russian courts, prisons, prosecutions and military deaths. *Designated a foreign agent in Russia.* | Open | Mediazona | 2026-11-19 |
| [Meduza](https://meduza.io/) | Read daily news and investigations about Russia in Russian and English. *Declared undesirable in Russia.* | Open | Meduza | 2026-11-19 |
| [OCCRP Aleph](https://aleph.occrp.org/) | Search public registries, gazettes and leaked document sets, including many Russian collections used in OCCRP investigations. *Now called Aleph Pro. Some collections need extra access granted by OCCRP (free for public-interest journalists). OCCRP is declared undesirable in Russia.* | Free login | Organized Crime and Corruption Reporting Project | 2026-11-19 |
| [OCCRP Russian Asset Tracker](https://www.occrp.org/en/project/russian-asset-tracker) | Find properties, yachts and companies abroad linked to Russian oligarchs and officials. *OCCRP is declared undesirable in Russia.* | Open | Organized Crime and Corruption Reporting Project | 2026-11-19 |
| [Proekt](https://www.proekt.media/) | Read long-form investigations into Russian elites, their wealth and the security services. *Returned 403 or a bot check to our checker; opens in a normal browser. Declared undesirable in Russia.* | Open | Proekt | 2026-11-19 (not reachable from our checker) |
| [The Insider](https://theins.ru/) | Read investigations into Russian intelligence operations, poisonings and the war. *Declared undesirable in Russia.* | Open | The Insider | 2026-11-19 |
| [Transparency International Russia](https://ti-russia.org/en/) | Read research on conflicts of interest, procurement and officials' assets. *The old domain transparency.org.ru now belongs to an unrelated loan-comparison site; do not use it. Transparency International was declared undesirable in Russia in 2023; TI Russia in exile is designated a foreign agent.* | Open | Transparency International Russia (in exile) | 2026-11-19 |

## Archives and history of pages

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [archive.today](https://archive.ph/) | Save a snapshot of a page, including many social media posts, and search existing snapshots. *Timed out to our checker; often shows a captcha. URL confirmed by a Wayback Machine capture (October 2026).* | Open | archive.today (anonymous operator) | 2026-11-19 (not reachable from our checker) |
| [Kommersant archive](https://www.kommersant.ru/archive) | Search Kommersant's business reporting back to the 1990s. | Open | Kommersant | 2026-11-19 |
| [Memory of the People (Pamyat Naroda)](https://pamyat-naroda.ru/) | Search Second World War military records, award documents, unit war logs and captured maps. *Showed a security check to our checker; open from a browser. URL confirmed by a Wayback Machine capture (August 2026).* | Open | Ministry of Defence of Russia | 2026-11-19 (not reachable from our checker) |
| [National Digital Archive (Ruarxive)](https://ruarxive.org/) | Find archived copies of Russian websites, media and government data saved before they were closed or changed. | Open | Infoculture | 2026-11-19 |
| [Presidential Library](https://www.prlib.ru/) | Read digitised historical documents, laws, maps and newspapers. | Open | Boris Yeltsin Presidential Library | 2026-11-19 |
| [Russian State Library catalogue](https://search.rsl.ru/) | Search the catalogue of Russia's national library, including digitised books and dissertations. *Many digitised items can only be read in library reading rooms.* | Partly paid | Russian State Library | 2026-11-19 |
| [Victims of political terror database](https://base.memo.ru/) | Search names of people repressed in the Soviet period. *Timed out from outside Russia; open from a browser, possibly from a Russian connection. URL confirmed by a Wayback Machine capture (March 2026). Russia's Supreme Court declared Memorial an extremist organisation in April 2026.* | Open | Memorial | 2026-11-19 (not reachable from our checker) |
| [Wayback Machine](https://web.archive.org/) | See past versions of any web page, including deleted Russian government pages, and save a page as evidence. *Many Russian government sites now block its crawler, so recent captures may be missing.* | Open | Internet Archive | 2026-11-19 |

## Language and research tools

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [DeepL Translator](https://www.deepl.com/translator) | Translate Russian documents and text into English and other languages. *Free tier has size limits.* | Partly paid | DeepL SE | 2026-11-19 |
| [Multitran](https://www.multitran.com/) | Look up specialist translations of Russian legal, financial and military terms. | Open | Multitran | 2026-11-19 |
| [OKVED classifier](https://classifikators.ru/okved) | Look up OKVED business activity codes and other official classifiers used in Russian company records. | Open | classifikators.ru (private) | 2026-11-19 |
| [Russian National Corpus](https://ruscorpora.ru/) | Check how a Russian word or phrase is used in context across millions of texts. | Open | Russian Academy of Sciences institutes | 2026-11-19 |
| [Sokr.ru](https://sokr.ru/) | Decode Russian abbreviations and acronyms, including military and bureaucratic ones. *JavaScript site: page loaded, search not machine-tested.* | Open | sokr.ru | 2026-11-19 |
| [Transliteration.ru](https://transliteration.ru/) | Convert Russian names into the Latin spellings used in Russian passports, to try spelling variants of company and official names. | Open | Transliteration.ru | 2026-11-19 |
| [Yandex Images](https://yandex.com/images/) | Run a reverse image search that often finds Russian-language pages and matching places. | Open | Yandex | 2026-11-19 |
| [Yandex Search](https://ya.ru/) | Search the Russian-language web, which Yandex often indexes better than Google, using operators such as site: and exact phrase. *yandex.ru now sends visitors to dzen.ru; search lives at ya.ru.* | Open | Yandex | 2026-11-19 |
| [Yandex Translate](https://translate.yandex.com/) | Translate Russian text, documents, web pages and photographed text, often handling names and slang well. *Showed a captcha to our checker; opens in a browser.* | Open | Yandex | 2026-11-19 (not reachable from our checker) |

## Contributing

Corrections matter more than additions. If a link has moved, a portal has started charging, or a description is wrong, please open an issue or a pull request.

To add a source, add an object to `research/entries.json` with these fields and run `python3 build_readme.py`:

```json
{
  "category": "Courts and law",
  "name": "Name of the source",
  "url": "https://...",
  "what": "One sentence on what a journalist can find there.",
  "access": "open | free login | captcha | paid | partly paid",
  "run_by": "Who runs it",
  "status": "ok | unreachable | changed",
  "checked": "YYYY-MM-DD",
  "note": "Optional caveat"
}
```

Please open the link yourself on the day you add it, and keep to the scope above: no people-search services and nothing built on leaked data.

## Related

- [india-osint](https://github.com/Ghongha007/india-osint): public records and open data for investigating India
- [china-osint](https://github.com/Ghongha007/china-osint): public records and open data for investigating China
- [usa-osint](https://github.com/Ghongha007/usa-osint): public records and open data for investigating the United States
- [uk-osint](https://github.com/Ghongha007/uk-osint): public records and open data for investigating the United Kingdom
- [ukraine-osint](https://github.com/Ghongha007/ukraine-osint): public records and open data for investigating Ukraine
- [ai-for-osint](https://github.com/Ghongha007/ai-for-osint): AI tools for investigators, with where each runs and its known limits
- [groundline](https://github.com/Ghongha007/groundline): check every sentence of a draft or AI summary against its source documents
- [chat2net](https://github.com/Ghongha007/chat2net): turn a chat or social-media export into a Gephi network
- [osint-skills](https://github.com/Ghongha007/osint-skills): agent skills for verification, geolocation, chronolocation and fact-checking
- [verify-mcp](https://github.com/Ghongha007/verify-mcp): an MCP server with keyless, read-only verification lookups

## Licence

The list is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The script is MIT. Compiled by [OSINT JOURNO](https://github.com/OSINT-JOURNO).
