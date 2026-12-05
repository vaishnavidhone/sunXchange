# SunXchange Product Requirements Document

**Document status:** Proposed product baseline for academic prototype  
**Version:** 1.0  
**Date:** 5 December 2026  
**Primary audience:** Four-member beginner engineering team, faculty reviewers, pilot-community stakeholders  
**Product type:** Simulated peer-to-peer energy marketplace and community energy-management platform

> **Important scope statement:** SunXchange is a software prototype for simulating community energy availability, demand, matching, and transaction records. It does not physically transfer electricity between homes, alter the public grid, replace a DISCOM, or create a legally enforceable electricity settlement. Any production deployment involving grid delivery, metering, open access, billing, or sale of electricity would require the relevant DISCOM, State Electricity Regulatory Commission, metering arrangements, approvals, and commercial model.

## 1. Product definition and problem statement

### 1.1 Problem

In a gated community, households may have different energy profiles at the same time. A solar-equipped house may generate more than it consumes, while another house may need additional energy. Today, residents typically lack a shared, transparent way to answer four questions:

1. How much energy is available or needed during a defined time interval?
2. Which household can be matched with which other household?
3. What quantity was proposed, accepted, delivered or merely recorded?
4. How should the community administrator investigate conflicts, stale readings, or failed matches?

The current information gap causes surplus energy to be invisible at community level, demand to be difficult to plan, and any proposed exchange to be hard to audit. The first product opportunity is therefore not to promise physical peer-to-peer electricity delivery. It is to create a trustworthy coordination and simulation layer.

### 1.2 Proposed solution

SunXchange provides a private marketplace for 20 homes. It ingests simulated readings in the academic prototype, derives surplus and deficit, allows sellers and buyers to publish time-bounded offers and requests, proposes compatible matches, records acceptance, and shows an auditable transaction ledger.

A listing represents an **energy allocation proposal** in kilowatt-hours (kWh) for a time interval. It is not proof that energy travelled from one home to another. The platform must use language such as “proposed exchange,” “matched quantity,” and “simulated settlement.” It must not use “power delivered,” “bill reduced,” or “electricity sold” unless those claims are supported by a future regulated integration.

### 1.3 Product principles

- **Simulation before automation:** use deterministic simulated data before installing IoT devices.
- **Measurement before matching:** every match must reference a reading, time interval, and data-quality status.
- **No false physicality:** software records coordination; it does not control the community electrical network in the MVP.
- **Human-auditable decisions:** a user can see why a match was proposed, accepted, rejected, expired, or cancelled.
- **Small-team simplicity:** build a modular monolith with one relational database, a simple web UI, and background jobs only where needed.
- **Regulatory humility:** treat regulatory feasibility as an external dependency, not an assumption in the product design.

## 2. Goals, non-goals, and success measures

### 2.1 Goals

The prototype will demonstrate that SunXchange can:

- represent 20 households and their roles;
- generate or import simulated interval readings;
- calculate surplus and deficit without double counting;
- create and discover listings by time window and quantity;
- produce deterministic, explainable matches;
- record a transaction lifecycle from draft through completion or exception;
- show community, household, and transaction dashboards;
- provide a baseline forecast and make forecast uncertainty visible;
- preserve an audit trail suitable for an academic demonstration.

### 2.2 Non-goals for the prototype

The prototype will not:

- physically route electricity between homes;
- control inverters, breakers, batteries, or loads;
- issue legally valid electricity bills or receipts;
- collect real money or initiate payment settlement;
- certify renewable-energy attributes or carbon credits;
- replace a DISCOM, licensed trader, meter-data-management system, or distribution operator;
- guarantee that simulated surplus equals exportable grid energy;
- expose one household’s detailed consumption to other households without explicit privacy rules.

### 2.3 Prototype success measures

The team should measure:

- **Data integrity:** 100% of accepted prototype transactions have a source reading, interval, quantity, and immutable event history.
- **Matching correctness:** automated tests cover interval overlap, quantity conservation, duplicate matching, stale data, and seller/buyer self-matching.
- **Explainability:** every proposed match displays the rule that caused it.
- **Usability:** a first-time user can publish a listing and review its status without team assistance.
- **Operational visibility:** the administrator can identify stale devices/readings, unmatched demand, failed jobs, and disputed transactions.
- **Performance target:** for 20 homes and 30 days of simulated 15-minute readings, a normal dashboard request should return within two seconds on the development environment.

## 3. Target users and personas

### Persona A: Solar prosumer / seller

**Example:** House 05. It generated 15 kWh in an interval or period, consumed 9 kWh, and has a calculated surplus of 6 kWh.

The seller wants a simple way to publish only a quantity that is actually available, specify when it is available, see whether it was matched, and understand what remains unmatched. The seller does not want to expose the household’s full load profile to neighbors.

**Primary needs:** surplus estimate, listing creation, match status, history, privacy controls, cancellation before commitment.

### Persona B: Energy buyer / deficit household

**Example:** House 12. It forecasts or records a 4 kWh deficit for a defined interval and wants a proposed match from a nearby community seller.

The buyer wants to state how much is needed, when it is needed, and whether price or renewable provenance is relevant in the simulation. The buyer needs a clear distinction between a proposed allocation and actual electricity supply.

**Primary needs:** demand request, matching, acceptance, unmet-demand visibility, history, notifications.

### Persona C: Community administrator

The administrator operates the private community instance. This person approves households, manages roles and tariff assumptions for the simulation, reviews data quality, resolves disputes, and exports reports.

**Primary needs:** configuration, user and meter mapping, data quality, intervention tools, audit logs, exception handling, community-level metrics.

### Persona D: Faculty reviewer or evaluator

This user may not operate the system daily but needs to inspect the product logic. They care about traceability, realistic limitations, reproducibility, test data, and whether the interface overclaims what the system does.

**Primary needs:** demo mode, scenario reset, rule explanations, sample reports, API or database documentation, visible scope disclaimers.

## 4. Roles and permissions

### 4.1 Household member

Can view their own household readings, derived surplus or deficit, listings, matches, transactions, forecasts, notifications, and profile. Can create, edit, pause, accept, reject, or cancel their own listings subject to lifecycle rules.

### 4.2 Seller

A household member with seller capability. Can publish surplus offers, subject to a quantity cap derived from validated available energy and any administrator-configured reserve margin.

### 4.3 Buyer

A household member with buyer capability. Can publish demand requests, subject to a quantity cap derived from validated deficit or a clearly marked manual request.

A single household may be both buyer and seller in different intervals, but the marketplace must not match a household against itself.

### 4.4 Community administrator

Can onboard households, assign house identifiers, configure intervals and simulation rules, manage meter/device mappings, approve or suspend accounts, view all community data, resolve disputes, re-run simulations, and export reports. Administrator actions must be audited.

### 4.5 System service account

A non-human identity used for ingestion, forecasting, matching, notifications, and scheduled jobs. It must have least-privilege access and must not be treated as an administrator in the UI.

## 5. Product scope by release

### 5.1 Implemented academic prototype target

The first credible prototype should implement:

- seeded 20-household community;
- simulated 15-minute generation and consumption readings;
- manual CSV import with validation;
- surplus and deficit calculation;
- seller offers and buyer requests;
- deterministic matching;
- transaction lifecycle and audit events;
- household and administrator dashboards;
- baseline forecasting using historical data and simple weather inputs if available;
- authentication and role-based access;
- visible simulation and regulatory disclaimer.

### 5.2 Future possibility, not prototype commitment

Future versions may explore real smart-meter adapters, inverter APIs, community batteries, demand response, regulated settlement, digital payments, dynamic prices, external weather services, utility/DISCOM integration, and interoperability standards. These are deliberately excluded from the MVP because each introduces safety, privacy, regulatory, hardware, or operational complexity.

## 6. Functional requirements

Requirement priority uses **M** for MVP, **S** for secondary prototype enhancement, and **F** for future.

### 6.1 Community and household management

- **FR-001 M:** The administrator shall create one community with a configurable name, timezone, currency display, interval length, and simulation mode.
- **FR-002 M:** The administrator shall create, edit, suspend, and archive up to 20 household records.
- **FR-003 M:** Each household shall have a stable public identifier such as House 05 and a private internal identifier.
- **FR-004 M:** The system shall map one or more users to a household and prevent a user from viewing another household’s private readings.
- **FR-005 M:** The administrator shall configure whether a household is enabled for selling, buying, or both.
- **FR-006 M:** The system shall show a permanent label that the community is a simulation unless a future deployment is explicitly configured as a regulated integration.

### 6.2 Reading ingestion and simulation

- **FR-007 M:** The system shall accept simulated generation and consumption readings at a fixed interval, initially 15 minutes.
- **FR-008 M:** Each reading shall include household, interval start, interval end, generation_kWh, consumption_kWh, source, ingestion time, and quality status.
- **FR-009 M:** The administrator shall generate reproducible scenarios using a seed, including sunny day, cloudy day, high demand, missing data, and conflicting data.
- **FR-010 M:** The system shall support CSV upload with a preview, row-level validation errors, and an all-or-nothing import option.
- **FR-011 M:** The system shall reject negative energy values, overlapping intervals for the same metric and household, invalid timestamps, and impossible interval durations.
- **FR-012 M:** The system shall mark readings as `VALID`, `SUSPECT`, `MISSING`, `ESTIMATED`, or `REJECTED`; it shall not silently replace a real or imported value.
- **FR-013 M:** A reprocessed reading shall retain the original value and create a new version or correction event.

### 6.3 Surplus and deficit derivation

For a time interval `t` and household `h`:

`surplus(h,t) = max(generation(h,t) - consumption(h,t) - reserve(h,t), 0)`

`deficit(h,t) = max(consumption(h,t) - generation(h,t), 0)`

The prototype may use `reserve = 0` by default, but the reserve must be a configurable field so that future deployments can preserve a household’s safety margin. Surplus and deficit must be calculated from the same interval definition and data-quality policy.

- **FR-014 M:** The system shall show the formula and input values behind each derived surplus or deficit.
- **FR-015 M:** The system shall cap a seller’s publishable quantity at validated surplus minus already committed quantity for overlapping intervals.
- **FR-016 M:** The system shall cap a buyer’s requested quantity at validated deficit where the request is marked `AUTO_DERIVED`; manually entered requests must be visibly labeled `MANUAL` and optionally require administrator approval.
- **FR-017 M:** The system shall prevent the same surplus unit from being committed to two accepted matches.

### 6.4 Listings

A listing is either an `OFFER` or a `REQUEST`.

- **FR-018 M:** A seller shall create an offer with interval start, interval end, quantity in kWh, optional simulated price, minimum acceptable quantity, and expiry time.
- **FR-019 M:** A buyer shall create a request with interval start, interval end, quantity in kWh, optional maximum simulated price, and expiry time.
- **FR-020 M:** The system shall require quantities greater than zero and within configured community limits.
- **FR-021 M:** The system shall require a time interval no shorter than the configured settlement interval and no longer than the configured maximum listing horizon.
- **FR-022 M:** A listing shall display its status: `DRAFT`, `OPEN`, `PARTIALLY_MATCHED`, `FULLY_MATCHED`, `ACCEPTED`, `EXPIRED`, `CANCELLED`, or `REJECTED`.
- **FR-023 M:** A user shall be able to cancel an open listing. Once accepted, cancellation shall create an exception workflow rather than silently deleting the listing.
- **FR-024 M:** A listing shall expose only the minimum information required for matching: anonymous or public household label, interval, quantity remaining, simulated price rule, and quality indicator. Detailed consumption history remains private.
- **FR-025 S:** A user shall be able to configure recurring listing templates, but each generated listing must still have its own identifier and validation.

### 6.5 Matching

The MVP shall use a deterministic rule-based matcher rather than a complex auction or blockchain design. This is easier to test and explain for 20 homes.

- **FR-026 M:** The matcher shall consider only open offers and open requests whose intervals overlap according to the configured policy.
- **FR-027 M:** The matcher shall exclude self-matches.
- **FR-028 M:** The matcher shall exclude listings with invalid, stale, rejected, or missing source readings unless an administrator has explicitly allowed estimated data.
- **FR-029 M:** The matcher shall calculate match quantity as the minimum of offer remaining quantity, request remaining quantity, and any validated interval availability.
- **FR-030 M:** The default priority shall be earliest valid interval, then lowest simulated seller price, then oldest listing creation time, with deterministic household ID as the final tie-breaker.
- **FR-031 M:** The matcher shall create a `PROPOSED` match before either party accepts it.
- **FR-032 M:** The system shall show the match explanation: overlapping interval, quantities, data-quality status, priority rule, and any quantity reduction.
- **FR-033 M:** Matching shall be idempotent. Re-running the same job shall not create duplicate match records.
- **FR-034 M:** The administrator shall be able to run matching for one interval, one day, or the full simulated dataset.
- **FR-035 S:** The system may support a community policy such as pro-rata allocation when demand exceeds supply, but it should not combine multiple policies without showing which policy was used.

### 6.6 Transaction lifecycle

The transaction is a record of a proposed or simulated allocation, not a physical electricity transfer.

Lifecycle:

`DRAFT → PROPOSED → ACCEPTED_BY_BUYER → ACCEPTED_BY_SELLER → COMMITTED → SIMULATED_SETTLED`

Alternative terminal or exception states:

`REJECTED`, `EXPIRED`, `CANCELLED`, `DISPUTED`, `FAILED_VALIDATION`, `REVERSED`.

- **FR-036 M:** Each transaction shall reference exactly one offer, one request, one buyer household, one seller household, an interval, quantity, price fields if enabled, and its current status.
- **FR-037 M:** The system shall record each state transition with actor, timestamp, reason, and source event.
- **FR-038 M:** Acceptance shall verify that both listings remain open or partially open, the quantity remains available, the data has not become invalid, and the acceptance deadline has not passed.
- **FR-039 M:** Once committed, quantity shall be reserved atomically so that concurrent acceptance cannot oversubscribe it.
- **FR-040 M:** `SIMULATED_SETTLED` shall mean that the platform completed its simulation ledger update. It shall not mean DISCOM settlement or physical delivery.
- **FR-041 M:** A disputed transaction shall freeze further automated settlement actions until an administrator resolves it.
- **FR-042 S:** The system may record a separate `MEASURED_OUTCOME` later, but it must not overwrite the original proposal or committed quantity.

### 6.7 Notifications and reporting

- **FR-043 M:** The system shall notify users in-app when a listing is matched, accepted, rejected, expiring, cancelled, or disputed.
- **FR-044 M:** Notifications shall not reveal another household’s private consumption or generation history.
- **FR-045 M:** The administrator shall export CSV or PDF-friendly reports for readings, listings, matches, transactions, exceptions, and audit events.
- **FR-046 S:** Email notifications may be added after in-app notifications are stable.

## 7. Listing and matching workflows

### 7.1 Seller workflow

1. The seller opens the household dashboard and selects a time interval.
2. SunXchange displays generation, consumption, reserve, derived surplus, data-quality status, and already committed quantity.
3. The seller selects “Create offer.” The default quantity is the remaining validated surplus, but the seller can choose a lower value.
4. The seller reviews interval, quantity, optional simulated price, minimum quantity, expiry, and the simulation disclaimer.
5. The system validates the offer and either publishes it as `OPEN` or explains the error.
6. The matcher proposes one or more matches.
7. The seller reviews the match explanation and accepts or rejects each proposal.
8. After both parties accept, the system marks the quantity committed and later moves it to `SIMULATED_SETTLED` when the interval closes and the scenario validation job succeeds.
9. The seller can see matched, unmatched, cancelled, disputed, and simulated-settled quantities.

### 7.2 Buyer workflow

1. The buyer opens the household dashboard and selects an interval.
2. SunXchange displays demand, generation offset, derived deficit, existing commitments, and forecast confidence if available.
3. The buyer creates a request for all or part of the deficit.
4. The system validates the request and publishes it as `OPEN`.
5. The matcher proposes compatible offers using the configured policy.
6. The buyer reviews seller anonymity, interval, quantity, simulated price, source quality, and match explanation.
7. The buyer accepts or rejects the proposal.
8. After bilateral acceptance, the transaction is committed and later simulated-settled.
9. If no suitable offer exists, the request remains open until expiry and is shown as unmet demand.

### 7.3 Administrator workflow

1. Configure the community and interval policy.
2. Load or generate a scenario.
3. Review data-quality exceptions.
4. Run validation and matching.
5. Review exceptions, oversubscription, stale readings, and unmatched demand.
6. Resolve disputes or invalidate affected listings.
7. Export an auditable report for demonstration.

## 8. Energy transaction validation rules

The following rules are mandatory because a marketplace can appear correct while producing impossible allocations.

### 8.1 Time rules

- All timestamps are stored in UTC and displayed in the community timezone.
- Every interval has a start and exclusive end.
- Intervals must align to the configured granularity, initially 15 minutes.
- A match is valid only for the overlap between offer and request intervals. If partial overlap is not supported in the first release, the system must reject it rather than silently round it.
- A listing cannot be accepted after expiry.

### 8.2 Quantity rules

- Quantity is measured in kWh, not kW. Power capacity may be stored separately in kW.
- Quantity must be positive and rounded to the configured precision, such as 0.01 kWh.
- `accepted quantity ≤ offered quantity`.
- `accepted quantity ≤ requested quantity`.
- `sum of committed quantities for an offer and interval ≤ validated surplus`.
- `sum of committed quantities for a request and interval ≤ validated deficit`, unless an administrator explicitly approves a manual request.
- Energy quantities are conserved in the simulated ledger. No transaction may create energy.

### 8.3 Data-quality rules

- A reading outside an acceptable freshness window is stale.
- A missing reading cannot support an automatic match.
- An estimated reading may support a proposal only when the community policy allows it; it should be marked with a lower confidence level.
- A corrected reading triggers revalidation of affected open and proposed matches.
- A committed transaction is not silently rewritten when a later reading changes. It becomes `DISPUTED` or `REVERSED` according to administrator policy.

### 8.4 Identity and conflict rules

- A household cannot buy from itself.
- Suspended households cannot create or accept listings.
- A user cannot accept a transaction on behalf of both buyer and seller unless an explicitly authorized administrator action records the reason.
- Every manual override requires a reason and audit event.

### 8.5 Price rules for the prototype

Price is optional and simulated. If enabled:

- the administrator configures a display currency and unit price;
- the system shows price per kWh and total simulated value separately;
- the prototype must label the amount “simulated value” and must not call it a bill, invoice, payment, or regulated tariff;
- no payment collection is included in the MVP.

## 9. Dashboard requirements

### 9.1 Household dashboard

The household dashboard shall show:

- current simulation date and selected interval;
- generation, consumption, surplus or deficit;
- data-quality and forecast-confidence badges;
- open offers and requests;
- proposed and accepted matches;
- committed and simulated-settled quantities;
- unmet demand or unused surplus;
- recent notifications;
- a clear explanation of what the figures do and do not mean.

The dashboard should prefer simple cards and one trend chart over a dense energy-market interface. A beginner team should prioritize decision clarity over visual complexity.

### 9.2 Community dashboard

The administrator dashboard shall show:

- total simulated generation and consumption;
- total available surplus and total deficit;
- match rate by energy quantity and by listing count;
- unmatched surplus and unmet demand;
- active listings and transaction status counts;
- data freshness and quality distribution;
- forecast error after actual simulated data becomes available;
- exceptions requiring action;
- a timeline of matching and settlement jobs.

Community totals must clearly distinguish **gross generation**, **gross consumption**, **derived surplus**, **matched quantity**, and **simulated settled quantity**.

### 9.3 Explainability panel

Every forecast and match should have a “Why am I seeing this?” panel. For a match, it should show interval overlap, quantity cap, priority rule, source quality, and any excluded alternatives. For a forecast, it should show the historical window, model type, input features, forecast horizon, and confidence band.

## 10. AI-based generation and demand forecasting

### 10.1 Product purpose

Forecasting is useful because a buyer may want to request energy before a deficit occurs and a seller may want to offer expected surplus. Forecasts should assist planning and discovery, not authorize physical delivery or guarantee availability. Weather and generation forecasts are inherently uncertain; forecast accuracy generally declines as the time horizon increases, and distributed PV is harder to forecast when site-specific system and near-real-time data are missing [4].

### 10.2 MVP forecasting approach

Do not begin with deep learning. For 20 homes, the first useful baseline is:

- **Solar generation:** persistence baseline, rolling median by household and time-of-day, then a simple gradient-boosted or random-forest model only if enough data is available.
- **Demand:** same-hour historical median plus day-of-week adjustment, with an optional simple regression using temperature and holiday flags.
- **Horizon:** next 15 minutes to 24 hours.
- **Inputs:** historical interval readings, hour, day-of-week, month, optional temperature/cloud cover, system capacity, and panel orientation where known.
- **Output:** point forecast, lower and upper bound, model version, training window, and confidence label.

The prototype must compare the AI candidate with a naive baseline. A model should not be promoted merely because it sounds advanced; it should outperform the baseline on a held-out period.

### 10.3 Forecast requirements

- **FR-047 M:** The system shall store forecast runs separately from actual readings.
- **FR-048 M:** Each forecast shall include target household, target interval, generated-at time, horizon, point estimate, lower bound, upper bound, model version, and confidence.
- **FR-049 M:** Forecasts shall never be treated as measured energy for transaction settlement.
- **FR-050 M:** The system shall calculate MAE or RMSE after actual data becomes available.
- **FR-051 M:** The UI shall show forecast error and confidence, not only a single number.
- **FR-052 S:** The system may forecast community aggregate generation and demand in addition to household forecasts.

### 10.4 Why the MVP avoids blockchain and complex AI

A blockchain does not solve missing or inaccurate meter data, physical grid constraints, or licensing. A deep-learning model trained on a small simulated dataset would create false precision. A transparent relational ledger and simple validated baselines produce a stronger academic demonstration and leave a credible path to future sophistication.

## 11. IoT and smart-meter integration possibilities

### 11.1 Integration levels

**Level 0 — simulated data, MVP:** deterministic generator and CSV import. No hardware dependency.

**Level 1 — read-only local telemetry, future pilot:** a gateway or inverter API periodically sends generation data; a separate non-invasive sub-meter or approved meter adapter may send consumption data. The platform stores raw payloads and normalized readings.

**Level 2 — utility-grade AMI integration, future regulated work:** integration with a DISCOM or approved advanced metering infrastructure. Indian AMI guidance describes two-way communication between smart meters and a Head End System, with meter data management, time synchronization, validation, event detection, security, and integration with other utility systems [3]. SunXchange should consume an approved interface rather than connect directly to meter control functions.

**Level 3 — control and demand response, future only:** dispatching batteries, EV chargers, inverters, or flexible loads. This requires explicit authorization, safety controls, fail-safe behavior, and utility/installer integration. It is out of scope for a beginner prototype.

### 11.2 Integration architecture

A future adapter should separate:

1. **Device connector:** protocol-specific communication with a meter, inverter, gateway, or utility API.
2. **Raw payload store:** immutable original messages for troubleshooting.
3. **Normalizer:** converts device data into a common interval schema.
4. **Validation pipeline:** checks timestamps, units, sequence gaps, resets, duplicates, and plausibility.
5. **Marketplace read model:** exposes only validated data required by the marketplace.

The platform should not send remote disconnect, load-control, firmware, or inverter commands in the MVP. AMI systems can support these functions, but their presence in a standard does not authorize a community marketplace to use them [3].

### 11.3 Interoperability direction

For future distributed-energy integrations, the team can evaluate standards such as IEEE 2030.5, which defines an application layer for utility management functions including demand response, load control, time-of-use pricing, distributed generation, and electric vehicles [5]. The PRD should treat this as an evaluation candidate, not a promise of compatibility.

## 12. Data model and database relationships

A PostgreSQL-compatible relational database is recommended. The prototype should use migrations and foreign-key constraints. Core entities are:

### 12.1 Core entities

- **Community:** `id`, name, timezone, simulation_mode, interval_minutes, currency, created_at.
- **Household:** `id`, community_id, public_label, status, buying_enabled, selling_enabled, reserve_policy.
- **User:** `id`, email or username, password_hash or external identity ID, status, created_at.
- **HouseholdMembership:** `user_id`, `household_id`, role, start_at, end_at.
- **Device:** `id`, household_id, type, external_id, provider, status, last_seen_at.
- **Reading:** `id`, household_id, device_id nullable, interval_start, interval_end, metric_type, value_kWh, source, quality_status, version, ingested_at.
- **DerivedBalance:** `id`, household_id, interval_start, interval_end, generation_kWh, consumption_kWh, reserve_kWh, surplus_kWh, deficit_kWh, calculation_version, quality_status.
- **ForecastRun:** `id`, model_version, training_window, generated_at, horizon, status.
- **ForecastPoint:** `id`, forecast_run_id, household_id, interval_start, metric_type, point_kWh, lower_kWh, upper_kWh, confidence.
- **Listing:** `id`, household_id, type, interval_start, interval_end, original_quantity_kWh, remaining_quantity_kWh, price_per_kWh nullable, source_mode, status, expires_at, created_at.
- **MatchProposal:** `id`, offer_listing_id, request_listing_id, proposed_quantity_kWh, rule_version, explanation_json, status, created_at.
- **Transaction:** `id`, match_proposal_id, seller_household_id, buyer_household_id, interval_start, interval_end, committed_quantity_kWh, simulated_value, status, committed_at, settled_at.
- **TransactionEvent:** `id`, transaction_id, from_status, to_status, actor_type, actor_id, reason, created_at.
- **Notification:** `id`, user_id, type, payload_json, read_at, created_at.
- **AuditEvent:** `id`, actor_type, actor_id, action, entity_type, entity_id, before_json, after_json, created_at.
- **Scenario:** `id`, community_id, seed, name, parameters_json, created_at.
- **JobRun:** `id`, job_type, scope, started_at, finished_at, status, error_summary.

### 12.2 Relationships

- One community has many households.
- One household has many users through memberships.
- One household has many devices and readings.
- Readings produce derived balances; derived balances do not replace readings.
- A listing belongs to one household and may have many match proposals.
- A match proposal links one offer to one request and may create one transaction.
- A transaction has many immutable transaction events.
- Forecast runs have many forecast points, which reference households and target intervals.
- All privileged changes create audit events.

### 12.3 Important database constraints

- Unique `(household_id, interval_start, interval_end, metric_type, version)` for reading versions.
- Exclusion or application-level constraint preventing overlapping accepted quantity beyond available quantity.
- Check constraints for non-negative quantities and valid interval order.
- Foreign keys with restricted deletion for transaction history.
- Soft deletion for households, listings, and users where historical references exist.

## 13. Security, privacy, and access control

### 13.1 Authentication and authorization

- Use a managed identity provider or a well-tested password library rather than implementing cryptography.
- Enforce role-based access control at the API and database query layer, not only in the UI.
- Scope household queries by `household_id` derived from the authenticated membership.
- Require step-up authentication or administrator confirmation for sensitive actions such as role changes, data exports, manual overrides, and bulk deletion.
- Use short-lived sessions, secure cookies, CSRF protection where applicable, and rate limiting for authentication endpoints.

### 13.2 Data minimization

Energy patterns can reveal occupancy, lifestyle, or appliance usage. The default community view should show aggregate or anonymized marketplace information. Detailed interval readings should be visible only to the household and authorized administrators. Do not publish exact household generation and demand to all residents unless the pilot explicitly obtains consent.

### 13.3 Application security

- Encrypt traffic with HTTPS in any deployed environment.
- Encrypt database backups and secrets.
- Store secrets in environment or secret management systems, never in source control.
- Validate CSV uploads, JSON payloads, timestamps, units, and IDs server-side.
- Use parameterized queries or an ORM safely.
- Log security events without logging passwords, access tokens, or unnecessary energy profiles.
- Back up the database and test restoration before the demonstration.
- Apply dependency updates and scan for known vulnerabilities.

### 13.4 Auditability

The audit log must be append-oriented. An administrator may correct data through a new version or event but must not erase the original event without a separately controlled retention process. This matters more than a blockchain for a small prototype because the key requirement is traceable state change.

### 13.5 Regulatory boundary

Indian electricity law assigns important responsibilities to distribution licensees and regulates open access through the appropriate commission. The Electricity Act states that a distribution licensee has duties to develop and maintain its distribution system and supply electricity, while open access is subject to conditions and charges determined through the regulatory framework [1]. Government material on Green Energy Open Access describes eligibility, charges, approvals, and DISCOM obligations, but it does not make a private software marketplace a substitute for those processes [2]. The product must therefore keep physical delivery and regulatory settlement outside the prototype boundary.

## 14. Edge cases and failure scenarios

### 14.1 Data failures

- **Missing generation reading:** mark the interval unavailable; do not automatically create an offer.
- **Duplicate upload:** detect by source ID or content hash; make ingestion idempotent.
- **Late reading:** accept as late data, re-run validation, and flag affected proposals.
- **Meter reset or negative delta:** retain the raw event and mark normalized value suspect.
- **Clock mismatch:** reject or quarantine readings outside tolerance until time alignment is repaired.
- **Different interval sizes:** normalize only through an explicit aggregation rule; never silently compare 5-minute and 15-minute values.

### 14.2 Marketplace failures

- **Demand exceeds supply:** apply the configured pro-rata or priority policy and show unmet quantity.
- **Supply exceeds demand:** leave remaining offer quantity open or expire it according to seller policy.
- **Both parties accept simultaneously:** use a database transaction and row-level locking/idempotency key.
- **One party rejects:** mark the proposal rejected and release reserved quantity.
- **Listing expires while match is pending:** prevent acceptance and mark proposal expired.
- **Seller cancels after buyer acceptance:** create an exception and notify the administrator; do not delete history.
- **Self-match attempt:** reject with a clear explanation.
- **Forecast predicts surplus but actual data shows deficit:** do not backdate or rewrite the proposal; mark forecast error and handle any affected transaction under the configured dispute policy.

### 14.3 Platform failures

- **Matching job crashes:** job status becomes failed; retry safely using idempotency keys.
- **Notification service is unavailable:** transaction state still commits; notification is retried separately.
- **Database unavailable:** fail closed for writes and show that no acceptance was recorded.
- **User loses connectivity during acceptance:** display final server state on refresh; never infer acceptance from a client-side button click.
- **Unauthorized export:** deny and record the security event.
- **Admin misconfiguration:** validate interval, precision, scenario seed, and policy changes before activation.

### 14.4 Safety and trust failures

The UI must never imply that a match guarantees power quality, physical delivery, backup supply, or bill credit. A match may be technically valid in the simulation while being physically infeasible in the real distribution network. The disclaimer is therefore a functional safety requirement, not decorative text.

## 15. MVP versus future enhancements

### 15.1 MVP for the four-person team

**Product and data:** one community, 20 houses, role-based accounts, simulated readings, CSV import, scenario generator, interval balances, data-quality flags.

**Marketplace:** offers, requests, deterministic matching, partial quantities, expiry, bilateral acceptance, simulated settlement, transaction history.

**Operations:** administrator dashboard, exception queue, job status, audit events, CSV export.

**Forecasting:** persistence or seasonal baseline, optional simple ML comparison, confidence bounds, forecast error metrics.

**Security:** authentication, role-based authorization, household data isolation, input validation, secure secrets, basic backups.

### 15.2 Post-MVP enhancements

- read-only inverter or approved meter adapters;
- weather API and calibrated local forecasting;
- community battery or virtual storage modeling;
- demand response recommendations;
- flexible appliance schedules;
- pro-rata allocation and configurable market mechanisms;
- privacy-preserving aggregation;
- utility/DISCOM integration assessment;
- payment gateway only after a legally reviewed commercial model;
- standards-based DER interoperability;
- mobile application and multilingual support;
- anomaly detection for tamper, outage, and sensor drift;
- energy certificates or carbon accounting only with validated provenance.

### 15.3 Explicitly deferred

Physical electrical switching, remote load control, inverter dispatch, automated payment, legally binding billing, and claims of grid delivery are deferred until a utility, safety, regulatory, and commercial workstream exists.

## 16. Technical architecture recommendation

Use a modular monolith for the prototype:

- **Frontend:** responsive web application with household and admin views.
- **Backend:** REST API with modules for identity, readings, balances, listings, matching, transactions, forecasts, notifications, and audit.
- **Database:** PostgreSQL-compatible relational database.
- **Background jobs:** one worker process for ingestion validation, matching, forecast generation, expiry, and notifications.
- **Storage:** object storage or local development volume for CSV uploads and report exports.
- **Observability:** structured logs, job status, basic error tracking, and health endpoint.

Avoid microservices, blockchain, real-time device control, and a separate data warehouse in the first release. The expected scale is 20 homes, not millions of meters. A modular monolith gives the team stronger consistency guarantees and less deployment overhead.

## 17. Four-person delivery plan

### Member 1: Product, UX, and test scenarios

Own personas, flows, wireframes, terminology, prototype disclaimers, acceptance criteria, and scenario catalog. Validate that each screen answers a real household or administrator question.

### Member 2: Backend and transaction domain

Own database schema, readings, derived balances, listings, matching, transaction state machine, validation, and audit events.

### Member 3: Frontend and dashboards

Own authentication screens, household dashboard, marketplace views, match explanations, admin dashboard, charts, and responsive behavior.

### Member 4: Data, forecasting, QA, and deployment

Own scenario generator, CSV ingestion, baseline forecasting, error metrics, automated tests, seed data, deployment scripts, backups, and demo readiness.

All four members should review the transaction invariants and security boundaries together. Those are cross-cutting risks.

## 18. Acceptance criteria for the academic demonstration

The prototype is ready for demonstration when the team can run the following scenario from a clean database:

1. Seed 20 houses and generate one day of 15-minute readings.
2. Show House 05 with generation of 15 kWh, consumption of 9 kWh, and 6 kWh derived surplus for a clearly defined interval or aggregation period.
3. Show House 12 with a 4 kWh deficit for the same relevant interval.
4. Create an offer for 6 kWh and a request for 4 kWh.
5. Run the matcher and show the 4 kWh proposal with an explanation.
6. Accept the proposal from both sides.
7. Demonstrate that the seller has 2 kWh remaining and the buyer’s 4 kWh request is fully matched.
8. Attempt a duplicate acceptance or oversubscription and show that validation blocks it.
9. Introduce a missing or corrected reading and show the affected item entering an exception state without deleting history.
10. Open the administrator dashboard and export the readings, match, transaction events, and audit trail.
11. Show the forecast separately from actual readings and explicitly state that the forecast does not settle a transaction.
12. Explain, in the final demo, that the system coordinates simulated allocations and does not physically transfer electricity between houses.

## 19. Open decisions before implementation

- Which Indian state and DISCOM context, if any, will the academic case study reference?
- Will the prototype use 15-minute or hourly intervals for the final demo? Fifteen minutes is more illustrative but creates more records.
- Will the simulated marketplace display prices, or only quantities? Omitting price reduces regulatory confusion.
- Should listings be visible by house label or anonymous seller ID? Anonymity better protects privacy.
- What reserve margin should be demonstrated: zero by default, or a configurable percentage?
- What is the approved policy for estimated readings: proposal-only, or no matching at all?
- Will the forecast use synthetic weather, a static weather file, or no weather in the first sprint?
- Which acceptance events must be bilateral, and which can be administrator-approved for demo convenience?

## References

[1]: https://cercind.gov.in/Act-with-amendment.pdf "The Electricity Act, 2003, with amendments"

[2]: https://www.pib.gov.in/PressReleasePage.aspx?PRID=1923863 "Ministry of Power: Green Energy Open Access Rules, 2022 overview"

[3]: https://www.ipds.gov.in/webappdocs/Whats_New_Files/ami_func_req.pdf "Central Electricity Authority: Functional Requirements of Advanced Metering Infrastructure in India"

[4]: https://www.irena.org/-/media/Files/IRENA/Agency/Publication/2020/Jul/IRENA_Advanced_weather_forecasting_2020.pdf "IRENA: Advanced Forecasting of Variable Renewable Power Generation"

[5]: https://standards.ieee.org/ieee/2030.5/11216/ "IEEE 2030.5-2023: Smart Energy Profile Application Protocol"
