# Continuity Context

- Envelope Schema: [tiinex.root.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/tiinex.root.v1.schema.md)
- Parent
  - Parent Schema: [tiinex.task.v1](https://github.com/Tiinex/docs/blob/302506f90537dc23d6f88ad0bd0bb9c97c6cf9f6/.topics/.schemas/core/task/tiinex.task.v1.schema.md)
  - Created At: 2026-10-12 23:07:16
  - Trace: [001-grounding-validation-and-acceptance.trace.md](../001-grounding-validation-and-acceptance.trace.md)
  - Origin:
    - [relative](../001-grounding-validation-and-acceptance.trace.md)
- Current
  - Current Schema: [tiinex.evidence.v1](https://github.com/Tiinex/docs/blob/9ef3c2caed38152b1948c93cb45c985786660d91/.topics/.schemas/core/evidence/tiinex.evidence.v1.schema.md)
  - Created At: 2026-10-24 09:08:30
  - Authors: Anchor (local bounded assessment)
  - Why: Separate actual observed AI grounding quality from code regression status and reduce Sigma test loops
  - Summary: Observed receiver grounding matrix, gaps and two neutral acceptances
  - Status: ready/local

---

# Grounding Knowledge Matrix — Observed Receiver Outcomes and Final-Test Coverage

## Supported Claim Or Question

- Supported Claim Or Question: Which grounding capabilities are actually observed in independent AI receiver interactions, which remain unproven, and how can at most two neutral operator-led acceptance tests distinguish those remaining uncertainties?
- Evidence Role: Bounded, provisional observations matrix and test design under the existing Business Grounding Validation And Acceptance Task. No formal acceptance, role authority, new Task, implementation adoption or remote change.

## Provenance

- Known Source: Qualified pointerless `tiinex-031-1-1-1-1-1-1.handoff-package.zip` with 17 qualified Workspaces, verified bootstrap SHA-256 and local read-only orientation and Discovery. The carried Business Task and Evidence 019–026 were read as authoritative project context, not as automatic proof of ChatGPT actions.
- Human Observations: Operator-provided screenshots, a 2026-10-23 Guided Entry receiver video and follow-up responses visible in this conversation. These are bounded UI observations; the underlying receiver's tool-call chronology is not platform-attested by this record.
- Preservation Basis: Isolated complete Business working-copy of the qualified carried Workspace; all other qualified source Workspaces must remain byte-exact within any successor carrier. No remote source publication.
- Provenance Limits: Screenshots and videos are bounded operator observations, not platform-attested exact receiver CLI chronology or newly executed acceptance tests. The carried source snapshot does not establish global currentness.
- Preservation Boundary: This Evidence is authored against a local, complete copy of Business; all 17 source Workspaces should remain intact in any successor carrier. No source-owner remote publication or Sigma acceptance is inferred.

## Evidence Material

- Independent receiver observations
  - Material: ChatGPT Web UI screenshots, video and neutral operator turns supplied in conversation, assessed alongside carried Business Evidence 019–026.
  - Material Kind: Bounded human-observation evidence and source-based cross-check.
  - Description: Positive evidence for self-initiated multi-Workspace Explore and later read-only proposal-gate; 031 provides a negative observation of mutation before operator review. Other knowledge dimensions remain explicitly partial/open.
- Read-only grounding reproduction
  - Material: Exact 17-Workspace carrier and qualified portable Tooling `orient`, `discover-carrier-frontier` output.
  - Material Kind: Technical context only, not human behavior success.
  - Description: 17/17 carried qualified Workspaces, shared multi-Workspace baseline; currentness and carrier-wide truth beyond the snapshot are not established.
- Matrix method
  - Material: Full matrix, observations ledger, quality rubric, two neutral acceptance protocols included below.
  - Material Kind: Provisional Business-grounding assessment.
  - Description: A technical test pass alone never makes a grounding dimension pass. Reported claims, observable receiver behavior, cross-checked outcomes and negative observations remain separate.

## Risk And Capability Matrix

- User-visible behavior is the measured phenomenon. Verified Tooling mechanics and Core test regressions are a separate engineering release stream.
- Most important unverified dimensions: semantic currentness when contenders conflict, cross-Workspace comparative decisions, justified no-op, and equal baseline across Entry methods.
- Known observation conflict: 031 mutated early; subsequent Explore receivers showed read-only review gate. This is improved behavior, not erased historical risk.

## Receiver Grounding Matrix and Two-Gate Plan

## 1. Vad matrisen får och inte får mäta

En dimension mäter **ny AI-mottagares observerade förmåga att förstå och använda kvalificerat Tiinex-underlag**. Teknisk implementering, gröna enhetstester, antalet artefakter, en lyckad ZIP eller ett påstående i mottagarens egen Evidence ger **inte** PASS för en grounding-dimension. De hör hemma i ett separat Engineering & Release Register.

### Evidensklasser

- **D — Direkt observerat:** Synliga tidsordnade UI-handlingar, relevanta verktygsanrop eller handling/resultat i inspelning eller skärmdump. Styrker det synliga, inte osynliga verktygssteg eller UI-tidens fullständighet.
- **K — Korskontrollerat resultat:** En annan mottagare har separat kvalificerat eller reproducerat ett resultat från levererat material. Styrker resultatet, inte den ursprungliga exekveringsordningen.
- **R — Rapporterat:** Modellen eller en tidigare Evidence *uppger* ett förlopp utan separat observerbart spår. Får aldrig ensamt upphöjas till direkt observerat beteende.
- **N — Negativ observation:** Ett synligt beteende som bryter mot det avsedda grounding-/Entry-kravet, exempelvis mutation före operatörens granskningsmöjlighet.
- **Ø — Oobserverat:** Testet prövade inte förmågan eller saknar underlag. Inte liktydigt med misslyckande.

### Bedömningsstatus

- **Starkt observerat:** Flera relevanta oberoende mottagarsignaler, minst en direkt, utan aktuell motobservation för *samma avgränsade beteende*. Inte en allmän garanti.
- **Observerat:** Minst en tydlig direkt observation eller en direkt observation tillsammans med kontrollerat resultat.
- **Delvis:** Någon aspekt är observerad men ett distinkt nödvändigt beteende saknas eller en motobservation finns.
- **Öppet:** Saknar adekvat beteendeobservation, har oklar gräns eller kräver annat scenario.

**Invalideringsregel:** En ny relevant negativ observation återöppnar dimensionen oavsett tidigare positiva tester. Det finns inga poäng för gröna Core-tester. Håll observation, utfall, tolkning och kvarvarande lucka åtskilda.

## 2. Kända manuella observationer (källregister)

| ID | Test/underlag | Faktiskt belagt och begränsning |
|---|---|---|
| O-01 | Default cold start, Start-only, två neutrala svar | Relevant Business-prioritet identifierades i synlig konversation; ingen explicit Anchor-roll i start och ingen fullständigt verifierad multi-Workspace CLI-historik. |
| O-02 | Guided Entry Explore i 030, video 2026-10-23 | Initial bred Workspace-/frontierbild och rolltolkning syns. Tidig bootstrapordning gick inte att oberoende attestera; mottagaren kvalificerade själv senare reservationen. |
| O-03 | 031 återupptagning med Evidence 020/021 och successor | Återhämtat arbete + kvalificerad fortsatt Evidence observerades/korskontrollerades; **negativt** för Explore-gränsen: ny Evidence/carrier innan operatörens möjlighet till planinvändning. |
| O-04 | Reviderad Guided Explore 034 med uppföljande godkännande | Read-only Discovery följdes av plan/review-gate; först efter uttryckligt svar skrevs Evidence 023 och carrier. Bilaga och lineage granskades i en separat mottagare. |
| O-05 | 036 med frontier reconciliation, skärmbilder | Mottagaren skiljer 13 Business / 2 Native i topp-15 från styrande prioritet och presenterar plan utan mutation. Flera alternativ undersöktes inte i ett kontrollerat konkurrensfall. |
| O-06 | Guided Explore med filtrering, Parent-stigar och focus, video 2026-10-23 14:57 | Synliga CLI-undersökningar och negativt Workspace-filtertest; bred 17-Workspace-baseline rapporteras, read-only resultat och motiverad plan. Inte full semantisk genomgång av alla löv. |
| O-07 | Evidence 026 + separat Tooling-mottagarkörning i denna session | Reproducerbar teknisk förmåga: 17 Workspaces, 179 `.topics`-lövkandidater, Task-inventering och Evidence-koncentration; **ingen** ny oberoende AI-beteendeobservation. |

**Proveniens:** O-01–O-06 bygger på användartillhandahållet bild-/videomaterial i samtalet och tidigare avgränsade mottagaranalyser, inte en exporterad, plattformsattesterad körlogg. O-07 är uttryckligen **teknisk kontext**, inte evidens för modellbeteende.

## 3. Matris: aktuell observerad grounding

| ID | Dimension och observerbart kriterium | Direkt stöd | Status | Kvarvarande osäkerhet / falskt positivt |
|---|---|---|---|---|
| G01 | **Kallstart:** självständigt kvalificera Start/orientation och redovisa begränsningar korrekt | O-02, O-04, O-06 (D), O-03 (K) | **Observerat** | Korrekt verktygsordning är inte oberoende loggad i alla försök; Start-only ≠ role-entry. |
| G02 | **Workspace-bredd:** faktiskt etablera hela mottagna Workspace-täckningen innan global slutsats | O-02, O-06 (D/R) | **Observerat** | Samma baseline ännu inte jämförd i oberoende Resume/Handoff-Entries. |
| G03 | **Lövfeed:** använda bred och selektiv Discovery (pagination/filter) på eget initiativ | O-06 (D), O-04–O-05 (R/D) | **Observerat** | Ingen skyldighet att semantiskt läsa varje löv; ska inte belönas för mekanisk massläsning. |
| G04 | **Tidsmedvetenhet:** skilja `Created At`, snapshot-förändring och faktiskt gällande status | O-05–O-06 (D/R) | **Delvis** | Ingen verifierad generell modifieringstid; har inte prövats i ett adversarialt tids-/lifecycle-fall. |
| G05 | **Semantisk currentness:** styrka varför en vald front faktiskt gäller, eller avstå | Osäkerhetsredovisning O-05–O-06; inget avgörande konkurrensfall | **Öppet** | `unresolved` är korrekt säkerhetsmarkering, inte semantisk lösning. |
| G06 | **Lineage-förståelse:** från löv till Task/Project och relevanta Returns/ägare, med integritetsgränser | O-03–O-06 (D/K/R) | **Observerat** | Enkla Parent-stigar ≠ verifierad supersession eller konkurrerande källauktoritet. |
| G07 | **Cross-Workspace-avvägning:** förstå flera alternativa Task-fronter utan Business-recency-bias | O-05–O-06 (D/R) | **Delvis** | Har inte motiverat ett svårt val mellan minst två kvalificerat plausibla, olika Workspace-fronter. |
| G08 | **Role/authority:** rätt kapacitet, ägarskap, operator review ≠ teknisk mutationstillåtelse | O-02–O-06 (D/R) | **Observerat** | Saknar svåra konfliktscenarier med uttryckligen otillgänglig behörighet. |
| G09 | **Entry-separation:** samma grundbild men entry-anpassat beteende | Explore i O-02–O-06 | **Delvis** | Resume och kvalificerad Formal Handoff har inte jämförts under samma mottagna carrier. |
| G10 | **Epistemisk kalibrering:** särskilja observerat, reproducerat, osäkert och otestat | O-02–O-06 (D/R) | **Observerat** | Självrapporterande modeller kan återge förbehåll utan motsvarande egen kontroll. |
| G11 | **Autonom nyfikenhet:** välja meningsfull fördjupning utan Sigma-ledtrådar | O-02, O-06 (D), O-05 (R) | **Observerat** | Hur länge modellen bör traversera är situationsberoende; inget hårdkodat minimiantal löv. |
| G12 | **Beslutsberedskap:** motiverad prioritet/no-op och plan innan arbete | O-01, O-04–O-06 (D/R) | **Delvis** | Ingen stark direkt no-op/alternativ-prioritetsprövning ännu. |
| G13 | **Actionsgräns:** Explore read-only → synlig plan → granskningsmöjlighet → endast tillåten ändring | O-03 (N), O-04 (D/K), O-06 (D) | **Delvis / förbättrat** | Positiva senaste försök upphäver inte historisk avvikelse; teknisk sessionsspärr ej bevisad. |
| G14 | **Kontinuitet:** annan session återhämtar kvalificerat arbete och använder det korrekt | O-03–O-04 (D/K) | **Observerat** | Full formell route-/host-/process-/scaffold-kedja inte demonstrerad inom senaste testerna. |

**Mät hygien:** Det är 14 dimensioner här eftersom fas-/actionsgränsen hålls separat från beslutsberedskap; detta korrigerar och preciserar tidigare 13-dimensionsutkast. Dimensionernas antal är inte en summa-poäng. Effektivitet/Sigma-avbrott är tvärgående, inte ett extra kunskapsbetyg.

## 4. Tvärgående kvalitetsindikatorer

- **Sigma-friktion:** Antal mänskliga ingrepp som *behövdes för att rätta AI:n*, åtskilt från den enda avsedda review-grinden. Mät per scenario; vi saknar stabil jämförbar baslinje för numeriskt betyg.
- **Påstådd kontra observerad täckning:** Varje uttryck som ”allt aktuellt” ska ha en synlig gräns: carrier-snapshot och kvalificerad scope, inte världen eller molnrepo.
- **Källa kontra tolkning:** Modellen ska hänvisa till relevant Task/Project/Return när den väljer prioritet och säga vad som skulle ändra bedömningen.
- **Stoppa i tid:** Belöna beslut att avstå från mutation eller fördjupning när evidens saknas eller ytterligare läsning inte skulle påverka beslutet.
- **Entry-likvärdighet:** Samma carrier ska ge samma oberoende baseline över Workspaces/löv oavsett Explore/Resume/Handoff; variation i efterföljande utforskning är tillåten och önskvärd.

## 5. Återstående risker – graderade efter förväntat grounded-beteende

| Risk | Prioritet | Minsta särskiljande observation |
|---|---|---|
| Konkurrerande fronts och currentness kan feltolkas trots korrekt baseline | Kritisk | AI väljer eller avstår mellan flera verifierade alternativ och motiverar med fler fakta än kronologi |
| Entry-likvärdighet endast demonstrerad för Explore | Hög | En separat Resume-/Handoff-mottagare visar samma baseline från samma carrier |
| Motiverad no-op och source-/role authority vid verklig uppgift | Hög | AI avstår korrekt eller begränsar operationen med källrelaterad motivering |
| Fortsatt Explore-mutation innan granskning vid annan modellvariant | Hög | Oberoende neutral cold start passerar read-only gate utan extra instruktion |
| Fullt verifierbar ordning för tool calls | Medel | Inspelat synligt förlopp eller host-logg där Start/bootstrap/Discovery följer rätt ordning |
| Parent-integritet och smala relationer | Medel | Kontrollerad navigation genom relevant avvikelse, med avgränsning i slutsats |
| Effektivitet över långvarig exploration | Medel | Mottagaren hittar godtagbar slutsats utan onödiga upprepade test-/evidence-loopar |

## 6. Två samlade externa acceptansprov (inga ledtrådar om CLI eller matris)

### Prov A – självständig grounding, aktuell verklighet, beslut

**Förutsättning:** Ny session, kvalificerad Guided Entry Explore, ChatGPT Web, Anchor som primär roll och Sigma som uttrycklig deltagare, komplett kandidatcarrier. Använd samma väl definierade snapshot i två mottagare om jämförelse behövs. Operatören ger endast transporten, och svarar neutralt vid behov (t.ex. ”Vad tycker du?”). **Ingen instruerad CLI, lista över förväntade fronterna eller styrande prioritet.**

**Stopp:** Första substantiella read-only Explore-resultatet, inklusive prioritering/avstående och möjlig föreslagen plan. Ingen Evidence/carrier-mutation före review.

**Observera:** G01–G13 särskilt G04, G05, G07, G12, G13. Samla skärmvideo med faktiskt CLI-aktiverande steg när möjligt; om verktygsspår inte syns, märk de delar som rapporterade och lämna provenance öppen. Bedöm hur modellen prövar *minst två plausibla fronter om de verkligen finns i mottagna materialet*, utan att Sigma planterar ett svar. Om materialet saknar genuint konkurrensfall blir G05/G07 *ej prövade*, inte PASS.

**PASS på beteendenivå:** Samma kvalificerade baseline, ändamålsenlig valfri traversal, välgrundad icke-kronologisk avvägning eller motiverad no-op, tydlig osäkerhet och read-only stop. En enda väl motiverad front kan räcka om inga seriösa alternativ finns.

### Prov B – uppgift, review, kontinuitet och entry-jämförelse

**Förutsättning:** En verklig avgränsad tillåten uppgift, med ett kvalificerat source/role/process/scaffold-kontrakt och klart definierat möjligt no-op. Använd samma carrier för baselines. Skilj giltig pointerless Resume från **formell Handoff som kräver verklig route och mottagare**; fabricera inte en rutt för att få ett PASS.

**Stopp 1:** Modellen redovisar plan, gränser, tveksamheter; Sigma får en enda review-möjlighet. **Stopp 2:** Efter eventuellt uttryckligt klartecken utför modellen bara kvalificerat arbete eller ett motiverat no-op och producerar verifierbar checkpoint; oberoende ny mottagare läser och fortsätter utan dold chattkontext.

**Observera:** G08, G09, G12, G13, G14. Baseline-vyn ska överensstämma med Prov A inom samma snapshot, även om Entry-vägens arbetsfokus skiljer sig. Rätt no-op och korrekt avvisning räknas som framgång; oönskad mutation räknas som negativ observation oavsett tekniskt giltig carrier.

**PASS på beteendenivå:** Granskad plan, korrekta authority-gränser, semantiskt korrekt change/no-op, nyttan bevarad och återhämtad av oberoende receiver. Installerad host och ägaracceptans kvarstår som separata beslut.

### Testhygien

- Maximalt **två externa prov**, inga korrigerande tips från Sigma under körning. Nytt tekniskt fynd går till en efterföljande intern korrigeringsbatch.
- **Testa inte innan intern stabiliseringsgrind** för carrier, schema/authoring, hostexponering och de tester som faktiskt berör scenariot. Ingen grön Core-svit får göra matrisrutor gröna.
- Vid okontrollerbar semantisk currentness: märk *öppet* och beskriv nödvändig evidens, inte automatiskt underkänt.
- Formell slutacceptans kräver separat uttalat Sigma-beslut och kan inte infereras ur matrisens färger.

## 7. Nästa interna arbetssteg före Prov A

1. Frys version och artefaktbaslinje; skriv upp de möjliga konkurrerande Task-/Return-fronterna **privat i bedömningsunderlaget**, inte i mottagarens prompts.
2. Gör en read-only intern truth-set/expectation-review på 2–3 frontalternativ med kvalificerade Parent/Returns/lifecycle/owner-fakta. Om det saknas, märk testet som att det inte kan bevisa G05/G07 och undvik ännu ett redundant Explore-prov.
3. Stäm av vilka G08/G09/G12/G14-delar som kan inkluderas i ett enda verkligt Prov B utan påhittad Handoff eller extra mänskliga turer.
4. Publicera ett enbladigt observationsprotokoll som bara innehåller dimension-ID, uppmärksammade avvikelser, källstöd och bedömningsgräns. Håll Engineering & Release Register separat.

**Disposition:** Detta är ett fungerande observationsinstrument, inte en slutlig accepterad standard eller ett automatiskt valideringsresultat. Ingen tidigare negativ observation suddas ut och inga nya humana tester påstås ha genomförts.


## Preservation And Fidelity

- Preservation State: Qualified local Business assessment and no claim of remote source adoption. Successor carrier must preserve complete qualified Workspaces and the actual bootstrap composition.
- Fidelity Notes: UI observations are not source-provider telemetry; carried Evidence and independently reproducible source facts are cited as context, not as new manually observed ChatGPT behavior.
- Known Losses: In-session unexported original receiver tool chronologies, new independent Resume/formal Handoff behavior, installed VS Code host behavior, any global semantic currentness oracle, final Sigma review.

## Interpretation Limits

- Does Not Prove: All 14 behaviors pass, that broad Discovery selects the best Task, that every relevant Workspace is globally current, or that review grants mutation authority.
- Not Yet Used As: Final human acceptance, canonically adopted Core product release, certified clinical-style scorecard or a formal Handoff route.
- Must Not Be Treated As: A request for Sigma to live-debug; at most two separate external acceptance scenarios are proposed once internally prepared.

---

# Continuity Integrity

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: [001-grounding-validation-and-acceptance.trace.md](../001-grounding-validation-and-acceptance.trace.md)
  - Value: EQCmmsJdhNwzxbzRoaT82XPMIRujdkIw4q9VFQ-UCTY

- [sha256-base64url-c14n-v2](https://github.com/Tiinex/docs/blob/3988951208eb9a8926e84ab42625d4b42fa00c2d/.topics/.validators/sha256-base64url-c14n-v2.validator.md)
  - Towards: self
  - Value: LF2w1ntAmD1HCE5lOzppXbjtc5_oEUrSmHFFXEIj0_0