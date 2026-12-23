# WEST-A triage demo

A web app that walks one emergency department triage through this guide. A nurse picks a
patient and fills in the WEST-A triage form, the vital signs become FHIR Observations
through SDC template-based extraction, and the guide's CQL proposes NEWS2 and a triage
priority. The nurse confirms or raises it, the app records the NEWS2 and triage
Observations, and at discharge the stay is wrapped up as an HL7 Europe Hospital Discharge
Report.

**Try it:** <https://vadimperetok.in/west-a-triage-ig/demo/>. It keeps its data on the
public HAPI FHIR sandbox, so enter synthetic data only.

Built from open source parts: the HAPI FHIR JPA server with clinical reasoning, the CQF CQL
engine (`cql-execution`, `cql-exec-fhir`), the CSIRO AEHRC Smart Forms renderer and its
template extraction library, and the FHIR packages of this guide, SDC 4.0.0 and HL7 Europe
HDR 1.0.0. The app's screens and design are described in [`app/README.md`](app/README.md).

## Run it without a server

```sh
cd demo/lib && npm install && cd ../app && npm ci
npm run build:pages && npm run preview      # http://localhost:4173, data on the public sandbox
```

Build with `VITE_BACKEND=browser` instead to keep the data in the browser.

## Run everything locally

```sh
cd demo/lib && npm install && cd ../..
demo/hapi/start.sh                          # HAPI in podman, http://localhost:8080/fhir, capped at 2 GB
node demo/hapi/load.mjs output/package.tgz  # this guide's package: the ig-output artifact of a CI run
cd demo/app && npm ci
npm run build && npm run preview            # http://localhost:4173, /fhir proxied to HAPI
demo/hapi/stop.sh                           # when done; keeps the database volume, --purge deletes it
```

`load.mjs` loads the guide's conformance resources, terminology, Libraries,
PlanDefinitions, ActivityDefinitions and Questionnaire, and the example Patient,
Practitioner and Encounter. `npm run dev` works too, but takes more memory than the
preview server.

## Where the data lives

The app picks its FHIR store at runtime, under *Where the data lives* on the patient list,
and the header shows which one is in use.

| Store | What | Guideline runs |
|---|---|---|
| Public HAPI sandbox | `https://hapi.fhir.org/baseR4`, the default of the published demo | in the browser |
| This browser only | An in-memory store in `localStorage`, seeded with the guide's examples and two synthetic patients with earlier triages | in the browser |
| Another FHIR R4 server | Any base URL; `/fhir` is the local HAPI, proxied by the dev and preview servers. A server on another origin needs CORS | on the server when it can, else in the browser |

The choice is kept in `localStorage` (key `west-a-backend`). A link can set it with
`?server=public`, `?server=browser` or `?server=<FHIR base URL>`. Without a choice the
build's default applies: `VITE_BACKEND=public|browser`, `VITE_MOCK=1` (browser) or
`VITE_FHIR_BASE` (another server), and `/fhir` when none is set.

**The guideline engine.** The guideline runs on the server when its CapabilityStatement
offers `Library/$evaluate` and `PlanDefinition/$apply` and it holds
`PlanDefinition/west-a-triage`, as HAPI does after `load.mjs`. Otherwise, and always on the
public sandbox (no clinical reasoning, and anyone could change the guide's Libraries
there), `demo/app/src/services/guideline.ts` runs it in the browser: the ELM that the IG
Publisher translated, executed by `cql-execution` and `cql-exec-fhir` on the patient's
Observations, with the PlanDefinitions and ActivityDefinitions walked the way `$apply` does
into the same CarePlan. Both paths return the same result.

The guide's Questionnaire and terminology also come from the server when it has them, and
otherwise from the copies built into the app. The public sandbox is never asked for them.

### The public sandbox

The sandbox is shared with everyone and purged now and then, so the app:

- tags everything it writes with `https://vadi2.github.io/west-a-triage-ig/demo|west-a-demo`
  (`meta.tag`; new patients also get `HTEST`), and lists only patients with that tag;
- creates the triage nurse (`Practitioner/example-practitioner-triage-nurse`) with a PUT
  when the server does not have it;
- says so when a record has gone (404, 410, or HAPI's "not found" on a reference) and
  offers to start again from the patient list.

Anyone can read and change what is there, and it may be gone tomorrow.

## Layout

| Path | What |
|---|---|
| `input/fsh/questionnaire/` | The WEST-A triage Questionnaire (an IG artifact), with template-based extraction |
| `demo/app/` | The web app (Vite, React, TypeScript, Smart Forms renderer) |
| `demo/app/scripts/ig-assets.mjs` | Copies the guide's resources from a built package into the app |
| `demo/lib/` | Plain ES modules shared by the app and the end-to-end test (browser and Node 20) |
| `demo/hapi/` | Start, stop and load a local HAPI FHIR server (podman) |
| `demo/e2e/` | Headless end-to-end run, used by CI |
| `demo/pages/` | The landing page of the GitHub Pages site, and a `404.html` that sends the guide's canonical URLs to the current build |
| `.github/workflows/build.yml` | Builds the guide, then job `e2e` starts HAPI as a service container, loads the package and runs the end-to-end test |
| `.github/workflows/pages.yml` | Publishes the app and landing page to GitHub Pages after each successful build of main |
| `.github/workflows/hdr.yml` | Manual: builds the example discharge report with `demo/lib/hdr.js` and validates it against the HDR 1.0.0 Bundle profile |

## The guide's resources in the app

The app carries committed copies of what it takes from this guide, so that
`npm ci && npm run build` works from a fresh clone:

- `src/fixtures/questionnaire.json` and `src/fixtures/terminology/`: the Questionnaire and
  the ValueSets and CodeSystems it uses;
- `src/fixtures/guideline/`: the ELM of `FHIRHelpers`, `WestANEWS2` and `WestATriage`, the
  PlanDefinitions `west-a-triage` and `west-a-news2-calculation`, their
  ActivityDefinitions, and a `package.json` naming the package they came from.

After a change to the CQL, the PlanDefinitions, the Questionnaire or the terminology,
refresh them from the `ig-output` artifact of a CI run and commit the result:

```sh
cd demo/app
npm run ig-assets -- ../../output/package.tgz   # or an unpacked package directory
```

The Pages workflow does the same with the package it publishes, so the published demo
never lags the guide even when the committed copies do.

## Publishing

`.github/workflows/pages.yml` runs after each successful `Build IG` on main, or on demand
from the latest successful build of main. It downloads the run's `ig-output`, refreshes the
app's copies of the guide's resources, builds the app with `VITE_BACKEND=public` and
deploys:

| URL | What |
|---|---|
| <https://vadimperetok.in/west-a-triage-ig/> | `demo/pages/index.html`: links to the guide, the demo and the source |
| <https://vadimperetok.in/west-a-triage-ig/demo/> | The app |
| <https://vadimperetok.in/west-a-triage-ig/clinical-views.html> | The clinical views, which the guide's pages link to on build.fhir.org |
| any other path | `demo/pages/404.html`: a canonical URL such as `/StructureDefinition/west-a-patient` goes to its page in the current build, anything else to the guide's home page |

vadimperetok.in is the custom domain of the owner's GitHub Pages user site, so the guide's
canonical base `https://vadi2.github.io/west-a-triage-ig` redirects there. The app uses
relative asset URLs (Vite `base: './'`) and hash routes, so the same build runs at any
path. Pages must have *GitHub Actions* as its source in the repository settings.

## Questionnaire contract

The app and `demo/lib` rely on the Questionnaire `west-a-triage-questionnaire`
(`https://vadi2.github.io/west-a-triage-ig/Questionnaire/west-a-triage-questionnaire`,
version `0.1.0`) having these linkIds:

| linkId | Type | Meaning |
|---|---|---|
| `vitals` | group | Vital signs |
| `respiratory-rate` | integer | Breaths per minute |
| `oxygen-saturation` | integer | SpO2 % |
| `oxygen-flow` | decimal | Supplemental oxygen, L/min; 0 for room air |
| `systolic` | integer | Systolic blood pressure, mmHg |
| `diastolic` | integer | Diastolic blood pressure, mmHg |
| `heart-rate` | integer | Heart rate (or pulse), /min |
| `consciousness` | coding | ACVPU, from the WEST-A ACVPU value set |
| `temperature` | decimal | Body temperature, °C |
| `assessment` | group | Triage assessment |
| `chief-complaint` | coding | From the WEST-A chief complaint value set |
| `triage-criteria` | group | Triage criteria, enabled once `chief-complaint` is answered |
| `triage-criteria-none` | coding, repeats | `163` *Inga varningssymtom*, offered first for every complaint; while it is ticked, the warning symptoms and `uncoded-warning-symptom` are hidden |
| `triage-criteria-<n>` | coding, repeats | Warning symptoms of chief complaint `<n>`, from the WEST-A triage criterion value set, enabled when `chief-complaint` is `<n>` and `triage-criteria-none` is not ticked (none for complaints 2, 14, 18, 19, 25) |
| `triage-criteria-11`, `triage-criteria-30` | group | Gynaecology and trauma: one repeating coding item per heading of the manual, `triage-criteria-11-aaa` … `-aaf` and `triage-criteria-30-aag` … `-aaj` |
| `uncoded-warning-symptom` | boolean | A warning symptom that the list does not offer, enabled while `triage-criteria-none` is not ticked |
| `uncoded-warning-symptom-text` | string | That warning symptom, enabled when `uncoded-warning-symptom` is ticked |
| `complaint-priority` | coding | Its priority, from the WEST-A triage priority value set, enabled when `uncoded-warning-symptom` is ticked |
| `triage-criteria-needs` | coding, repeats | Needs and processes `159`-`162` (frail elderly, likely admission, sexual assault, intimate partner violence), offered for every complaint; each makes yellow the lowest priority (pp. 46-48) |
| `oxygen-scale-2` | boolean | NEWS2 SpO2 scale 2, on a physician's order |

The QuestionnaireResponse carries `subject` (Patient), `encounter` (Encounter), `author`
(Practitioner) and `authored`, and extraction takes the Observations' subject, encounter,
performer and effectiveDateTime from them.

## Library contract (`demo/lib`)

Plain ES modules for the browser and Node 20. Run `npm install` in `demo/lib` for
`extract.js`'s dependency, which the app's build imports from there too.

### `extract.js`

`extractVitals(questionnaire, questionnaireResponse)` returns a Promise of a transaction
Bundle with the 7 vital sign Observations (blood pressure as one Observation with two
components), each conforming to its WEST-A profile. Pass the Questionnaire as published,
with its extraction templates. Throws when the QuestionnaireResponse has no `subject` or
`authored`.

### `cds.js`

Talks to the FHIR server and runs the guideline.

**`fhir(base)`** returns `{ request, read, search, create, update, transaction, operation(path, parameters?, { method }) }`.

**`runTriage(client, { patientId, encounterId, practitionerId, complaintPriority, yellowAsLowest, scale2, triageCriteria })`**
returns `{ news2, proposedPriority, vitalParameterPriority, provisional, summaries, carePlan }`,
by `PlanDefinition/west-a-triage/$apply` and `$evaluate` of `Library/WestANEWS2` and
`Library/WestATriage`. It takes 1-15 s on HAPI, so show progress.

Inputs:

- `complaintPriority`: `'1'`-`'4'`, a Coding, or `null` (the override is optional).
- `triageCriteria`: codes or Codings of the WEST-A triage criterion code system, the needs
  `159`-`162` among them.
- `yellowAsLowest`: only for a client that does not pass the needs as criteria; the app
  does not use it.

Outputs:

- `news2`: `{ total, risk, scale2, scores, derivedFrom }`. `scores` is keyed by the CQL
  definitions: `Respiration Rate Score`, `Oxygen Saturation Scale 1 Score` *or*
  `Oxygen Saturation Scale 2 Score`, `Supplemental Oxygen Score`,
  `Systolic Blood Pressure Score`, `Pulse Score`, `Consciousness Score`,
  `Temperature Score`. `derivedFrom` references the latest vital sign Observation of each
  kind, which the CQL scored.
- `proposedPriority`, `vitalParameterPriority`: Codings of the WEST-A triage priority code
  system, or `null`. Nothing is proposed until NEWS2 is complete and the warning symptoms
  are assessed (a symptom, `163`, or `complaintPriority`).
- `provisional`: `{ total, risk, missing, priority }`, what is known so far:
  - `total`: the sum of the parameter scores measured so far, or `null`;
  - `risk`: its clinical risk band, `'low'`, `'low-medium'`, `'medium'`, `'high'` or `null`;
  - `missing`: the parameters not yet scored, in chart order, named by their component
    slices in the NEWS2 profile (`'respirationRate'`, `'oxygenSaturationScale1'` or
    `'oxygenSaturationScale2'`, `'airOrOxygen'`, `'systolicBloodPressure'`, `'pulse'`,
    `'consciousness'`, `'temperature'`), and `[]` when NEWS2 is complete;
  - `priority`: a Coding of the triage priority code system, the most urgent of the
    provisional NEWS2 colour, the warning symptoms, `complaintPriority` and the needs, and
    `null` only when nothing is known.

  All are lower bounds that can only rise as data comes in, and they equal `news2.total`,
  `news2.risk` and `proposedPriority` once those are there. Show a provisional green as
  "at least green", while a provisional red or orange already holds.

**`news2Observation({ news2, provisional?, patientId, encounterId, performerId, effectiveDateTime, derivedFrom?, id? })`**
returns a WEST-A NEWS2 Observation, with `derivedFrom` defaulting to `news2.derivedFrom`.
Without `provisional` it is `final` and needs a complete NEWS2. With the `provisional` of
`runTriage` it is a `preliminary` NEWS2 with total `provisional.total` and only the scores
measured so far; it throws when nothing is measured yet, or when all seven are (record a
final one then).

**`triageObservation({ priority, chiefComplaint, news2?, proposedPriority?, vitalParameterPriority?, patientId, encounterId, performerId, effectiveDateTime, note?, derivedFrom, criteria, id? })`**
returns a WEST-A Triage Observation with each criterion as a component. `news2` may be the
Observation, an id, or a Reference (a `urn:uuid` inside a transaction). Throws when
`priority` is lower than a red or orange `proposedPriority` or `vitalParameterPriority`
(WEST-A p. 8), so a red NEWS2 counts even when nothing is proposed.

The builders write `language: 'sv'`, so give Swedish displays (those of the code system) or
none.

**CQL parameters** are named exactly as in the libraries: `Triage Criteria` (List<Code>),
`Complaint Priority` (Code), `Yellow As Lowest Priority` (Boolean) and
`Use Oxygen Saturation Scale 2` (Boolean). `Triage Criteria` is every answer of every item
whose linkId starts with `triage-criteria`, in FHIRPath on the QuestionnaireResponse
`repeat(item).where(linkId.startsWith('triage-criteria')).answer.value`. HAPI 8.12 passes a
list parameter given only once as a single value, which the CQL then sees as null, so
`cds.js` sends a single criterion twice.

### `hdr.js`

`dischargeReport({ patient, encounter, author, organization?, vitals, news2, triage, dischargeDate?, dischargeSummary?, language?, fhirBase? })`
returns a document Bundle conforming to the HL7 Europe HDR 1.0.0 Bundle profile. It takes
*one* NEWS2 and *one* triage Observation: the app passes the latest triage of the stay, the
NEWS2 it was based on and the vital signs that NEWS2 was scored from, and says so on screen.
Without `organization` it names a placeholder emergency department. Throws when the
resources disagree on `language`.

## Ground rules

- The development machine is small (6 GB RAM, no swap), so do not run SUSHI, the IG
  Publisher, the FHIR validator or any other Java locally, apart from the capped HAPI
  container, started only when needed and stopped afterwards. Builds and validation run in
  GitHub Actions.
- Synthetic data only, above all on the public sandbox.
