<div align="center">

<img src="media/cover.png" alt="ShopPilot AI" width="100%" />

# 🛒 ShopPilot AI: Smart Shopping Assistant Agent

**An AI salesperson that never sleeps.** Customers say what they need in plain English or Persian, and ShopPilot searches the store's live catalog, compares the best options and replies with a buy link.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?logo=fastapi&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Claude%20%7C%20OpenAI%20%7C%20Ollama-7c5cff)
![Tool Calling](https://img.shields.io/badge/Agent-Function%20Calling-22d3a6)
![Languages](https://img.shields.io/badge/Languages-English%20%2B%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-f5b84a)
![Tests](https://img.shields.io/badge/tests-10%20passed-brightgreen)
![Status](https://img.shields.io/badge/priority-high-ff6b81)

</div>

---

## 🎬 Demo

<div align="center">
<img src="media/demo.gif" alt="ShopPilot AI demo" width="100%" />

▶️ **[Watch the full demo video (61 s, MP4)](media/ShopPilot-AI-demo.mp4)**

</div>

> *"یک لپ‌تاپ برای برنامه‌نویسی تا ۱۰۰۰ دلار می‌خواهم"*: "I want a laptop for programming, up to $1000."
>
> In a fraction of a second the agent calls **`search_products` → `compare_products` → `check_stock` → `get_buy_link`**. It then returns the 3 best in-stock laptops, each with a 0–100 fit score and the reasons behind it, a side-by-side comparison, and a one-click checkout link.

---

## 💡 The problem it solves

Every online store answers the same questions again and again: *"Which laptop is good for coding?" "Is there something cheaper?" "What's the difference between these two?"* Customers who don't get a quick answer leave.

**ShopPilot AI** sits on top of the store's existing product API and turns those questions into sales:

| | Without ShopPilot | With ShopPilot |
|---|---|---|
| Customer question | Waits for support or gives up | Gets an answer in under a second, 24/7 |
| Choosing a product | Opens 15 tabs and compares specs by hand | Gets 3 ranked picks, each with the reasons spelled out |
| Path to purchase | Search → filter → product page → cart | One message → **buy link** |
| Support load | Repetitive pre-sales tickets | Handled automatically |
| Measurement | Unknown | Every link carries UTM tags, so you can see the revenue the assistant brings in |

**Business value:** 📈 more conversions and higher average order value through smart upsell suggestions · 📉 fewer repetitive support questions.

---

## ✨ Features

- 🧠 **LLM agent with real tool calling.** The model decides which store APIs to call and in what order; nothing is hard-coded per query.
- 🔎 **Live catalog only, no hallucinated products.** Every recommendation comes from a tool result: real prices, specs and stock.
- 📊 **Explainable ranking engine.** Each use case (programming, ML, gaming, student, travel, creative, office) has weighted criteria such as RAM, CPU, SSD, battery, weight, GPU, display and keyboard. Products get a **fit score (0–100)** plus readable reasons, for example *"strong CPU performance, weaker battery life"*.
- ⚖️ **Side-by-side comparison** with the winner on each spec and an overall pick.
- 🔗 **Tracked buy links.** Cart links carry UTM and affiliate tags and expire after 24 hours.
- 💬 **Multi-turn memory.** Follow-ups such as *"compare them"*, *"something cheaper"* and *"buy link for the second one"* work naturally.
- 🌍 **Bilingual: English and Persian (فارسی).** Persian digits, RTL rendering, and replies in the customer's own language.
- 💸 **Budget-aware upsell.** If a clearly better product sits just above the budget, the assistant mentions it once.
- 🚫 **Never recommends out-of-stock items.** Low stock is flagged.
- 🔌 **Plug in any LLM:** Anthropic Claude, OpenAI, any OpenAI-compatible local server (Ollama, vLLM, LM Studio), or a built-in offline planner that needs no API key.
- 🛡️ **Graceful degradation.** If the LLM provider fails, the assistant falls back automatically and the customer still gets an answer.
- 🖥️ **Polished chat UI** with product cards, animated fit bars, and a live "agent activity" panel that shows each API call as it happens.
- 📈 **Analytics endpoint** reporting messages, tool calls and buy links generated.

---

## 🏗️ Architecture

<img src="media/how-it-works.png" alt="How it works" width="100%" />

```mermaid
flowchart LR
    U["🙂 Customer<br/>(web chat / API)"] -->|message| API["FastAPI<br/>/api/chat"]
    API --> AG["ShoppingAssistant<br/>session memory · system prompt"]
    AG --> LLM{{"LLM provider<br/>Claude · OpenAI · Ollama · Offline"}}
    LLM -- tool calls --> TB["ToolBox"]
    TB --> T1["search_products"]
    TB --> T2["compare_products"]
    TB --> T3["check_stock"]
    TB --> T4["get_buy_link"]
    TB --> T5["get_product_details"]
    T1 & T2 & T3 & T5 --> CAT[("Product catalog<br/>+ ranking engine")]
    T4 --> CART["🛒 Cart / checkout<br/>(UTM-tagged)"]
    TB -- JSON results --> LLM
    LLM -->|answer + cards + links| API --> U
```

**The agent loop:** the user message and the system prompt go to the LLM together with 5 tool definitions in JSON Schema. The model calls tools, gets JSON back and repeats this (up to *N* rounds) until it can answer. The server then collects product cards, the comparison table and buy links from the tool trace and sends them to the UI.

### 🧰 Tools exposed to the LLM

| Tool | What it does |
|---|---|
| `search_products` | Filters by category, budget, use case, RAM, brand and keywords; ranks in-stock items by fit score; returns the reasons and any option slightly over budget |
| `get_product_details` | Full specs, rating, reviews and stock for one product |
| `compare_products` | Side-by-side table, the winner on each spec, a fit score per product and an overall pick |
| `check_stock` | Real-time units, a low-stock flag and the delivery estimate |
| `get_buy_link` | Creates a tracked add-to-cart checkout link that expires after 24 hours |

### 🔬 How the fit score works

```
fit = 100 × ( 0.62 · spec_fit(use_case)      # weighted criteria for the use case
            + 0.18 · rating                  # normalised star rating
            + 0.05 · social_proof            # log(#reviews)
            + 0.15 · value_in_budget )       # sweet spot ≈ 88% of the budget
```

For *programming* the weights are RAM 30% · CPU 25% · SSD 10% · display 10% · keyboard 10% · battery 10% · weight 5%. Every score comes with its top strengths and its weakest point, so the LLM can explain *why* in plain words.

---

## 🖼️ Screenshots

| Persian request → ranked picks | Follow-up comparison | English, any category |
|---|---|---|
| <img src="media/screenshot-persian.jpg" /> | <img src="media/screenshot-compare.jpg" /> | <img src="media/screenshot-english.jpg" /> |

---

## 🧪 Example conversation

```text
👤  I need a laptop for programming under $1000
⚙   search_products(category=laptop, max_price=1000, use_case=programming)
⚙   compare_products([lp-002, lp-012, lp-001])
⚙   check_stock(lp-002) → get_buy_link(lp-002)
🤖  🥇 ASUS Zenbook 14 OLED: $949 · fit 76/100 (strong SSD, great OLED display)
    🥈 Lenovo IdeaPad Slim 5: $699 · fit 71/100 (strong CPU, best value)
    🥉 Lenovo ThinkPad E14 Gen 6: $899 · fit 70/100 (best keyboard)
    My pick: Zenbook 14 OLED, 14 in stock, 1-day delivery → [Buy now]
👤  something cheaper
🤖  ASUS Vivobook 16: $629 · Dell Inspiron 15: $549 …
👤  buy link for the first one
🤖  👉 Add to cart & checkout (valid for 24 hours)
```

---

## 🛠️ Tech stack

`Python 3.12` · `FastAPI` · `Pydantic v2` · `Anthropic SDK` · `OpenAI SDK` (and any OpenAI-compatible server: Ollama / vLLM) · `JSON-Schema function calling` · vanilla `HTML/CSS/JS` chat UI (RTL-aware, Vazirmatn font) · `pytest` · `Docker`

**REST API:** `POST /api/chat` · `GET /api/products` · `GET /api/products/{id}` · `GET /api/metrics` · `GET /api/health` · `DELETE /api/sessions/{id}`

---

## 🔒 Source code

This repository is a **public showcase**: the demo, the architecture and the documentation.
The full source code (agent, tools, ranking engine, API, UI, tests and Docker setup) is kept **private**.

Interested in using ShopPilot AI in your store, or in a code walkthrough? **Get in touch** 👇

---

## 👤 Author

**Deniz NoorMohammadzadehMaleki** · AI Engineer (LLMs, agents, reasoning and uncertainty) · Senior Frontend Developer

[![GitHub](https://img.shields.io/badge/GitHub-Deniznmm-181717?logo=github)](https://github.com/Deniznmm)

<details>
<summary><b>🇮🇷 خلاصه به فارسی</b></summary>

<div dir="rtl">

**ShopPilot AI** یک دستیار خرید هوشمند برای فروشگاه‌های اینترنتی است. مشتری می‌پرسد: «یک لپ‌تاپ برای برنامه‌نویسی تا ۱۰۰۰ دلار می‌خواهم.» دستیار با فراخوانی APIهای فروشگاه (جست‌وجو، مقایسه، موجودی و لینک خرید) محصولات موجود را پیدا می‌کند، بر اساس امتیاز تناسب رتبه‌بندی و مقایسه می‌کند و لینک خرید مستقیم می‌دهد.

- **هوش مصنوعی:** LLM + جست‌وجوی محصولات + فراخوانی ابزار (Function Calling)
- **ارزش تجاری:** افزایش فروش و کاهش پرسش‌های تکراری پشتیبانی
- **زبان‌ها:** فارسی و انگلیسی، با پشتیبانی کامل از راست‌به‌چپ
- **مدل‌ها:** Claude، OpenAI، مدل‌های محلی (Ollama/vLLM) یا حالت آفلاین بدون کلید API

کد کامل پروژه خصوصی است و این مخزن فقط برای معرفی و نمایش پروژه است.

</div>
</details>

<sub>© 2026 Deniz NoorMohammadzadehMaleki. All rights reserved. See [LICENSE](LICENSE).</sub>
