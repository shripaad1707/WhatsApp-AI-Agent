<div align="center">

# WhatsApp Support Agent

**Customer support on WhatsApp where every fact comes from the database and a person takes over when it matters**

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Gemini](https://img.shields.io/badge/Google_Gemini-1A73E8?style=flat-square&logo=googlegemini&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio_WhatsApp-F22F46?style=flat-square)

</div>

A support and sales agent for a made-up shop, AuraLoop Electronics. Customers ask about orders, refunds and products on WhatsApp. The agent looks everything up before it answers, and fixed rules decide when a human should take over.

## How it works

```mermaid
flowchart LR
    A[WhatsApp message] --> B[Signature checked<br/>customer recognised]
    B --> C{Asks for<br/>a person?}
    C -->|Yes| H[Ticket and handover]
    C -->|No| D[Recent chat and<br/>shop policies]
    D --> E[Gemini agent<br/>calls tools]
    E <--> F[(Orders, products,<br/>customers, tickets)]
    E --> G{Decision engine<br/>plain rules}
    G -->|Safe| I[Reply sent]
    G -->|Not safe| H
```

## Highlights

- **No made-up facts.** Order status, delivery dates and refund rules come from tool calls on real records.
- **The AI never decides on a handover.** Low confidence, orders above $200, unclear refunds and "talk to a human" are fixed rules in [`engine.py`](app/decision_engine/engine.py).
- **A held draft is never sent.** On a handover the customer gets an acknowledgement and the team gets a ticket.
- **Everything can be replayed.** Each tool call and each decision is stored, and `GET /conversations/{id}/audit` shows the trail.
- **Tested live** on Twilio's WhatsApp sandbox, with Supabase and Gemini behind it.

## Example

> **Customer:** where is my order?
>
> **Agent:** Your most recent order (ORD-100016) for the DimGray Phone Case Structure was delivered on August 18, 2026!

Behind it: one order lookup, confidence 1.0, no handover. Names and orders are generated test data.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # then fill in the values
python -m alembic upgrade head                      # tables
python -m scripts.seed_data                         # test customers and orders
python -m app.knowledge_base.ingest                 # shop policies
uvicorn app.main:app --reload
```

Try it without WhatsApp:

```bash
python -m scripts.simulate_message --phone "whatsapp:+1555100003" --message "where is my order?"
```

You need a Supabase project, a Gemini key and, for real messages, a Twilio WhatsApp sandbox. The [engineering notes](docs/engineering-notes.md) cover the setup, the live tests and the problems solved on the way.

## Tests

```bash
python -m pytest -q      # 19 tests, no keys needed
```

They cover the refund rules, the handover rules and the agent's tool loop with a scripted model.

---

Built by **Shripaad Koduri**, Hyderabad, India.
[Portfolio](https://shripaad-portfolio17.vercel.app) · [GitHub](https://github.com/shripaad1707) · [shripaad17@gmail.com](mailto:shripaad17@gmail.com)
