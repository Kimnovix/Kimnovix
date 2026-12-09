# Dennis K. Njagi | Kimnovix

**I build scheduled reports, stock alerts and AI assistants that take repetitive record-keeping off Kenyan farms, agro-vets and clinics.** Your numbers arrive in your inbox on schedule, checked, without anyone compiling them by hand.

Background: animal science and day-to-day livestock production, which is why the tools are built around the records farms and clinics actually keep (Excel sheets, CSV exports, delivery notes, contracts).

---

### Try These Live

| App | What it does | Link |
|---|---|---|
| Agro-Vet 24/7 Assistant | Answers price, bulk discount, M-Pesa, delivery and returns questions in English, Swahili or Sheng, only from the shop's own documents, and cites the file behind each answer | https://nova-agrovet-assistant.onrender.com |
| Complaint Reply Drafter | Turns an angry customer message into a calm, ready-to-send reply in seconds | https://kimnovix-complaint-responder.onrender.com |
| Egg Production Tracker | Records daily egg counts through a web form and a JSON API | https://kimnovix-egg-tracker.onrender.com |
| Browser Coach | A prediction tool that runs entirely in the browser, no install | https://kimnovix.github.io/browser-coach |

*The Render apps run on a free tier. The first load after a quiet spell takes 30 to 50 seconds.*

---

### What I Build

**1. AI Client Operations Suite** ([kimnovix-ai-client-operations](https://github.com/Kimnovix/kimnovix-ai-client-operations))
- **Problem:** small businesses lose hours every week compiling sales, stock and production figures by hand, and answering the same customer questions on WhatsApp.
- **What it does:**
  - A Monday 7:00 AM livestock digest that turns daily headcount, mortality and feed records (Excel or CSV) into exact KPIs, week-on-week changes, threshold alerts and a short summary written from the checked figures. Installs with a double-click.
  - An evening sales email and a 7:00 AM dispensary stock alert that say exactly what to reorder, scheduled to retry through power cuts and dropped internet.
  - Contract and document Q&A over PDF and Word files, with page citations.
  - A 24/7 customer support assistant that answers only from the business's own documents (live above).
- **Tools:** Python, Anthropic Claude API, Flask, Gunicorn, Render, pandas, openpyxl, automated self-tests on every module.
- **Result:** reports are produced and emailed unattended on schedule, and the livestock digest checks its AI-written summary against the computed numbers before sending it.

**2. Kimnovix Agri-OS** ([kimnovix-agri-os](https://github.com/Kimnovix/kimnovix-agri-os))
- **Problem:** farms often work without reliable internet, so calculations live in notebooks and memory.
- **What it does:** offline decision support for livestock and crop calculations (dose volumes from formularies, irrigation and compost estimates, a swine behaviour model), in English or Kiswahili, through a Streamlit terminal or a webhook. Every number comes from fixed formulas, never from AI-generated text.
- **Tools:** Python 3.11, FastAPI, Streamlit, Docker Compose, CI tests.
- **Result:** the same question always gives the same answer, with no cloud dependency. Decision support only: every veterinary figure carries the Kenya Veterinary Board notice and needs sign-off by a registered professional.

**3. SMP Tracker** ([smp-tracker](https://github.com/Kimnovix/smp-tracker))
- **Problem:** daily fitness check-ins gave no early signal of whether a goal would be hit.
- **What it does:** scores each day's inputs with a trained Random Forest classifier and returns a prediction, a confidence score and a coaching note, plus a weekly JSON report.
- **Tools:** Python, scikit-learn, pandas.

**4. API Dashboard** ([api-dashboard](https://github.com/Kimnovix/api-dashboard))
- **Problem:** community performance data was scattered and hard to read at a glance.
- **What it does:** a terminal dashboard that parses raw member data, charts a 7-day step volume and exports a structured JSON summary in one command.
- **Tools:** Python standard library.

**5. Browser Coach** ([browser-coach](https://github.com/Kimnovix/browser-coach))
- **Problem:** users needed predictions without installing Python or running a server.
- **What it does:** the prediction and coaching logic running fully in the browser, with a session history.
- **Tools:** JavaScript, DOM API.

---

### What I Offer

- **Scheduled reports and stock alerts** from the Excel or CSV files you already keep, emailed on a fixed day and time.
- **A customer support assistant** that answers only from your own price list, policies and FAQ, in English, Swahili or Sheng.
- **Document Q&A** for contracts, supplier agreements and policies, with page references.
- **Small Flask web apps** for data entry and tracking, deployed and maintained.

**Not offered yet:** WhatsApp Business API or M-Pesa Daraja integration, native mobile apps, or animal diagnosis and dosing advice.

---

### Contact

Email **kimnovix@gmail.com** with what you track today and how long it takes. I reply with what can be automated first.
