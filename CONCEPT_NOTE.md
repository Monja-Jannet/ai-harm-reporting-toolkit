# Counting the uncounted: community reporting of AI and neurotechnology harms in Latin America

**Concept note · Draft v0.1 · December 2026**
Author: Monja Jannet · Status: concept stage. No software exists yet, and no partnership is confirmed.
Prepared for a Mozilla Foundation Fellowship 2027–28 application (Track I, Embedded, with Fundación Kamanau, Chile, as proposed host).

---

## 1. The problem

AI systems and neurotechnologies already harm people's rights in Latin America: automated decisions in public services, chatbots talking to children, devices that collect brain data, and machine translation used where a wrong word changes a medical or legal outcome. Very few of these harms are recorded.

The two largest public trackers depend on the media. The OECD AI Incidents Monitor (AIM) collects incidents from news articles. It does not yet accept direct reports; an open submission process is being developed. The AI Incident Database (AIID) also builds mainly on published reports. So a harm enters the global record only if a journalist writes about it.

This leaves out the people who are least visible in the news and most exposed to harm: Indigenous communities, children and adolescents, people with low literacy, migrants and others in vulnerable situations. They also face practical barriers to reporting:

- **Mistrust and fear:** they do not trust institutions, or fear being identified.
- **Literacy and format:** forms assume confident written Spanish.
- **Uncertainty:** people often do not know whether "AI" was involved at all.
- **Language:** some people prefer to speak in their own language.

## 2. What I will build: an open reporting toolkit

The toolkit is designed to plug into Kamanau's work, not to replace it. It has four parts:

1. **A machine-readable harm classification.** It extends the OECD harm types with categories the trackers do not have yet (see section 3). Published as JSON and openly licensed, so any tracker can use it. A first draft is in this repository: [`taxonomy/harm-categories-v0.1.json`](taxonomy/harm-categories-v0.1.json).
2. **An open-source reporting form.** Anonymous by default, written in plain language, with an option to record a voice message instead of writing. Paid **community intermediaries** (trusted people from the community, such as health promoters, teachers or Mapuche organisations) can help people report, or report on their behalf with consent. A report can say "I am not sure AI was involved". Reviewers then check this. Voice messages in Indigenous languages are listened to and summarised by paid native-speaker intermediaries; there is no automatic transcription.
3. **An export to the OECD common reporting framework.** Reviewed reports are mapped to the 29 criteria of the OECD framework (2025), so that cases from Latin America can enter global tracking once the OECD opens direct submissions.
4. **Guides.** For reviewers (how to verify and classify a report), for data protection (what is stored, for how long, who can see it), and for adoption (how another organisation can run the toolkit).

## 3. Draft harm categories (v0.1)

I checked the current classifications of the OECD AIM and the AIID (December 2026):

- **Mistranslation.** Neither has a category for AI mistranslation or language exclusion. AIM files the 2023 case of AI translation errors in US asylum applications under general harm types, with affected stakeholders "Other". AIID holds several machine translation incidents (for example Incident 532, on Afghan asylum claims), but they are filed under general headings such as "unequal performance across groups", not as translation harms.
- **Neural data.** Neither has a category for it. AIM lists the 2023 Chilean Supreme Court ruling on brain data (the Emotiv case) only under "human or fundamental rights".
- **Children.** These are *not* missing as a group: AIM already tags "Children" as an affected stakeholder. What is missing are child-specific *types* of harm. A 2026 study of 1,331 child-related incidents makes the same point.

| ID | Category | Description | Example | Status |
|---|---|---|---|---|
| LANG-01 | AI mistranslation with rights impact | An AI translation error changes the meaning of health, legal, asylum, benefits or consent information, and a person is harmed. | AI translation errors in asylum applications in the US, 2023 (OECD AIM). | New |
| LANG-02 | Language exclusion | A service uses AI that does not work in the person's language or variety, so they cannot use the service or be understood. | *Illustrative:* a health line's voice bot cannot understand Spanish spoken with a strong Mapudungun influence and ends the call. | New |
| LANG-03 | Misrepresentation of an Indigenous language or culture | AI produces false text, speech or images that it presents as an Indigenous language or tradition. | *Illustrative:* a chatbot invents a "Mapudungun" text that a school then uses as teaching material. | New |
| NEURO-01 | Neural data collected or kept without valid consent | Brain or nervous-system data is collected, kept, shared or reused without free and informed consent. | Chilean Supreme Court orders a company to delete a user's brain data, 2023 (Emotiv case). | New |
| NEURO-02 | Mental states inferred without consent | Neural, biometric or behavioural data is used to infer attention, emotions or intentions, and the result is used to decide about a person. | *Illustrative:* a school tracks pupils' "attention" with a headset and uses the scores in assessment. | New |
| CHILD-01 | Manipulation or sexualised content aimed at a minor | An AI system encourages self-harm, creates emotional dependence or exposes a minor to sexual content. | Companion chatbots exposing minors to sexual content (several cases in OECD AIM, 2025–26). | Refines existing |
| CHILD-02 | Profiling of children in education or welfare | A child's data is used to score, rank or flag them, with effects on schooling or family services. | *Illustrative:* a risk score flags a family to social services based on school absence data. | Refines existing |

Every report also carries four **context fields**. They record what the trackers miss today:

- whether AI involvement is confirmed, suspected or unknown;
- the language of the report;
- the channel (written, voice, or via an intermediary);
- whether the affected person belongs to a group that the news rarely covers.

The neurotechnology categories will be defined together with Kamanau, which leads this area. All categories will be tested with communities and changed during the fellowship.

## 4. Twelve-month plan

| Quarter | What happens | Output |
|---|---|---|
| **Q1** Jun–Aug 2027 | Map documented AI and neurotechnology harms in Chile and why so few reach trackers such as the OECD AI Incidents Monitor. Gather first cases with Kamanau. Build partnerships with 2–3 community groups and intermediaries. Write the data protection plan. | Open baseline report; first set of cases; data protection plan reviewed by Kamanau |
| **Q2** Sep–Nov 2027 | Interviews and workshops with community intermediaries on which harms matter most. Hire a freelance developer, who builds a first prototype. | Harm classification (adding AI mistranslation, neural data and child-specific harm types); classification guide; prototype |
| **Q3** Dec 2027–Feb 2028 | Co-design and test the reporting form with community partners: anonymous, plain language, voice option, Indigenous languages, intermediary mode. | Reporting form built into the prototype |
| **Q4** Mar–May 2028 | Pilot in Chile with the first real reports; refine the classification. Map the fields to the OECD framework. Public release, guides, and training for Kamanau staff. Plan adaptation for other Latin American countries. | Pilot report; OECD-compatible export; Toolkit (form, classification, OECD export and guides) under open licences; extension plan |

**Picture of done (May 2028):** an open, documented toolkit that Kamanau uses in Chile, with a tested classification, a reviewed set of pilot reports, an export to the OECD format, and a second organisation ready to adopt it.

## 5. Roles

- **Monja Jannet (fellow):** designs and leads the project; writes the harm classification, the guides and the review process; manages the developer. Brings research on AI ethics, data governance and AI translation quality.
- **Fundación Kamanau (host):** neurorights and legal expertise, community trust and contacts in Chile, legal review of reports, and leadership on the neurotechnology categories.
- **Freelance developer (paid from the project budget):** builds the form, the data storage and the export.
- **Community intermediaries (paid):** co-design the form, help people report, and review reports in their language.

## 6. Principles

- **With communities, not about them.** Intermediaries are paid and co-design the tool.
- **Safety first.** Reports are anonymous by default, data is kept to a minimum, and nothing is published without consent.
- **Open by default.** Code under an open-source licence (e.g. MPL-2.0); classification and guides under CC BY 4.0. Individual reports are never published openly.
- **Build on existing work.** OECD framework, AIID, and Taraaz's Multilingual AI Safety Evaluation Lab, whose licence model (no use for training by large AI labs) can protect community data.

## 7. Evidence so far

- Evaluation materials for AI translation into Mam and Q'eqchi' (Mayan languages), and a dated check (13 December 2026) showing that Google Translate covers both but not K'iche'. A pilot with native-speaker evaluators is planned for February–March 2027.
- This concept note and the draft harm classification v0.1.

---

## Resumen en español

**Contar a quienes no se cuentan.** La IA y la neurotecnología ya afectan derechos en América Latina, pero pocos casos quedan registrados. Los principales registros internacionales (el monitor de incidentes de IA de la OCDE y la AI Incident Database) dependen sobre todo de noticias de prensa, por lo que faltan los casos de comunidades indígenas, niñas, niños y adolescentes, personas con baja alfabetización y otros grupos vulnerables.

Propongo un kit abierto para reportar estos daños de forma segura, en cuatro partes: (1) una clasificación de daños legible por máquina, con categorías que hoy faltan, como errores de traducción automática y datos neuronales; (2) un formulario de código abierto, anónimo, en lenguaje sencillo y con opción de mensaje de voz, apoyado por intermediarios comunitarios remunerados; (3) una exportación al marco común de reporte de la OCDE; y (4) guías de revisión, protección de datos y adopción.

Con la Fundación Kamanau, el kit se probaría en Chile durante doce meses (junio 2027 a mayo 2028). Kamanau aporta su experiencia en neuroderechos y derecho. Todo sería de licencia abierta, para que otras organizaciones lo adopten, empezando por Guatemala, donde reportar en idiomas mayas es una prioridad.

*Borrador v0.1. Etapa de concepto: todavía no existe software y la colaboración con Kamanau no está confirmada.*

---

### Sources checked (December 2026)

- OECD, [Overview and methodology of the AI Incidents and Hazards Monitor](https://oecd.ai/en/incidents-methodology)
- OECD (2025), [Towards a common reporting framework for AI incidents](https://www.oecd.org/en/publications/towards-a-common-reporting-framework-for-ai-incidents_f326d4ac-en.html)
- OECD AIM: [AI translation errors jeopardize US asylum cases](https://oecd.ai/en/incidents/2023-09-18-13f7); [Chilean court orders deletion of AI-collected brain data](https://oecd.ai/en/incidents/2023-09-12-104e); [AI chatbots pose psychological and privacy risks to children](https://oecd.ai/en/incidents/2026-02-19-48a3)
- AI Incident Database: [CSETv1 taxonomy](https://incidentdatabase.ai/taxonomy/csetv1/); [Incident 532](https://incidentdatabase.ai/cite/532/)
- Jiao et al. (2026), [Safe by Benchmark, Unsafe in Practice: Lessons from 1331 Child-Related AI Incidents](https://arxiv.org/pdf/2610.34705)
