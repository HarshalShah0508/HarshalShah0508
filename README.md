I design and build landing pages that score 100 on Lighthouse and are written to convert — then wire up the automations and chatbots behind them.

**[harshalshah.vercel.app](https://harshalshah.vercel.app)** — services, work, and published prices.

Computer Science at BITS Pilani, software engineering intern at Qualcomm where a tool I built is used by 1,000+ engineers. Available for freelance work.

### What I build

| | |
| --- | --- |
| **Landing pages** | One page built to turn a visitor into an enquiry. Copy, design, build, deploy. From $600 / ₹20,000. |
| **Business websites** | Three to five pages with real SEO, a blog you can post to, and analytics configured. From $1,500 / ₹45,000. |
| **Automations** | What happens after the form is submitted — intake, routing, acknowledgement, alerts, and an error path that tells you when it breaks. From $1,100 / ₹35,000. |
| **Chatbots** | Answers from your own documents, citing the page, refusing what the documents do not cover. From $900 / ₹30,000. |

Fixed prices, published, in both currencies. Usually seven to ten days from brief to live.

### Selected work

**[HotSeat](https://hotseatai.in)** — a live interview platform, in beta, built from the candidate's own resume. Questions that could only be put to you, follow-ups when an answer scores below the bar, and voice, written notes and code from a six-language sandbox graded as one submission. 70+ pre-launch users across 10 interview domains. A prompt-injection vector — a resume carrying instructions the model would follow — was found and closed with visibility-aware PDF sanitisation.

**[portfolio-work](https://github.com/HarshalShah0508/portfolio-work)** — the services site and the client-style builds behind it, all live.

- [A dental clinic homepage](https://harshalshah.vercel.app/work/thirtytwo-dental/case-study) built badly on purpose, then rebuilt. Lighthouse performance 48 → 93 and SEO 54 → 100 on throttled mobile; largest contentful paint 32.6s → 3.0s; page weight 6,261 KB → 335 KB.
- [A six-page business site](https://harshalshah.vercel.app/work/northbridge) with a notes section, article metadata, and a support chatbot that cites the handbook page it answered from.
- [Three SaaS landing page concepts](https://harshalshah.vercel.app/concepts) in three visual directions, sharing one component layer.

100 across all four Lighthouse categories on desktop, on every route, enforced by a script that fails the build otherwise.

**[grounded-doc-chatbot](https://harshalshah.vercel.app/work/grounded-chatbot)** — retrieval chat over your own PDFs, and it is running on that page: ask it something the handbook covers, then try to make it answer something it should not. Two independent refusal layers — a retrieval threshold that declines off-topic questions before the model is called at all, and a system prompt that catches what slips past. Seven questions against the running service: six answered with page citations, one declined before any API call, zero invented answers. [Source](https://github.com/HarshalShah0508/grounded-doc-chatbot).

**[SmartFlow](https://harshalshah.vercel.app/work/smartflow)** — enquiry automation on n8n. Validation, duplicate detection, Google Sheets, customer acknowledgement, owner alert, daily report, and a failure path that alerts rather than losing the lead. 45 of 45 through after retries were added; 8 of 8 unique IDs under simultaneous load; no records lost during simulated Gmail and Sheets outages. [Source](https://github.com/HarshalShah0508/SmartFlow).

**[CAT Prep Platform](https://harshalshah.vercel.app/work/cat-prep)** — adaptive test prep where the weak-concept ledger actually drives question selection rather than decorating a chart. FastAPI, PostgreSQL, 1,200+ seeded past-paper questions. [Live demo](https://cat-prep-nu.vercel.app), credentials on the case-study page.

### Engineering work

[harshalshah0508.github.io/portfolio](https://harshalshah0508.github.io/portfolio/) — backend systems, concurrency, payments, and LLM pipelines. Written for engineering teams rather than for clients.

### Contact

harshal05shah@gmail.com — I reply within one working day, and I say so in the first reply if I am not the right fit.
