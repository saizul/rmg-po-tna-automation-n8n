# RMG Buyer PO to TNA Automation — Garment Order Follow-up for Bangladesh Factories

Merchandisers in Bangladesh's garment industry rebuild a TNA (Time and Action) sheet by hand for every buyer PO and chase buyers, mills and the floor by e-mail. This system extracts the PO from the buyer's e-mail, back-schedules the TNA from the ex-factory date and sewing capacity with a green, amber or red risk rating, and writes the buyer acknowledgement, mill booking e-mail, team tasks and weekly update.

**▶ Live demo:** https://n8n.saizul.com/form/demo-rmg-tna  
**📄 Case study:** https://saizul.com/project/?id=rmg-po-tna-automation

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

A late lab dip or fabric booking silently pushes the ex-factory date, and the buyer hears about it too late. TNA sheets are copied from old orders, lead times are not checked against capacity, and missing PO details are discovered after production starts.

## Architecture

```mermaid
flowchart LR
  S0["Buyer e-mail<br/><small>PO text or PDF</small>"]
  S1["SW1 · PO extractor<br/><small>AI · qty, colours, FOB, dates</small>"]
  S2["SW2 · TNA engine<br/><small>rules · back-scheduling · RAG</small>"]
  S3["Risk flag<br/><small>buffer days vs lead times</small>"]
  S4["SW3 · Follow-ups<br/><small>AI · buyer, mill, team</small>"]
  S5["Weekly update<br/><small>to buyer</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Build TNA (public form) | Accepts the buyer e-mail (a fictional PO is pre-filled) and sewing capacity, then renders order data, TNA and e-mails. |
| SW1 · Extract PO | Free LLM extracts buyer, PO, style, fabric, quantity by colour, size ratio, FOB price, terms, ex-factory date and what is still missing. |
| SW2 · TNA calendar | Deterministic back-scheduling of 14 milestones from lab dip to ex-factory using standard knit lead times and capacity, with buffer days and a RAG rating. |
| SW3 · Follow-ups | Writes the buyer acknowledgement with open questions, the fabric mill booking e-mail, team tasks, a weekly update and a Bangla brief for the floor. |

## Try the demo

1. Open the demo: a fictional buyer PO e-mail is pre-filled.
2. Change the ex-factory date or capacity and see the risk rating change.
3. Use the generated e-mails as a template for real orders.

## What it changes

- A TNA in a minute instead of an hour per PO
- Unrealistic ex-factory dates are flagged on day one
- Missing PO details are asked before production, not after
- In production: buyer e-mails read from the merchandising inbox, TNA written to Google Sheets or the ERP with daily reminders

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-extract-purchase-order-ai.json` — BD4 · RMG PO · 1 Extract purchase order (AI)
   - `workflows/sub-2-build-tna-calendar-rules.json` — BD4 · RMG PO · 2 Build TNA calendar (rules)
   - `workflows/sub-3-buyer-supplier-follow-ups-ai.json` — BD4 · RMG PO · 3 Buyer + supplier follow-ups (AI)
   - `workflows/main-rmg-po-tna-automation.json` — BD 4 · RMG Buyer PO → TNA → Follow-ups (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Can it read PO PDFs?**  
Yes in production: the PDF text is extracted first. The demo accepts pasted e-mail text.

**Are the lead times fixed?**  
No. Lead times per milestone, product type and buyer are a small table you control; the demo uses typical knit values.

**Can it remind people before a milestone is late?**  
Yes. A daily schedule checks every open TNA and alerts the responsible merchandiser and manager.

**Does it work for woven and sweater orders?**  
Yes, with a different milestone template per product category.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
