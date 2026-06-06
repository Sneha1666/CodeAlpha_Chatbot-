# AI Assistant (Task 2: Chatbot for FAQs)

An intelligent, client-side FAQ assistant engineered as part of my AI Internship. This application utilizes Natural Language Processing (NLP) foundations—including string tokenization, text normalization, and vector space Cosine Similarity—to instantly map user inquiries to correct reference intents without needing an external database or server stack.

---

## 🚀 Key Features

* **Native NLP Processing Suite:** Tokenizes and normalizes human text strings seamlessly inside the browser engine.
* **Vector Math Intent Matching:** Utilizes multi-dimensional token vectors to establish precise semantic overlaps rather than relying on brittle, exact-keyword matching.
* **Confidence Filtering Threshold:** Implements a strict mathematical validation limit ($0.25$) to handle ambiguous queries gracefully, defaulting to adaptive fallback prompts if the match confidence is insufficient.
* **Real-time Analytics HUD Panel:** Displays an operational insight tray below the conversation thread showing extracted text tokens and computed similarity match values in real-time.
* **Premium Glassmorphic Design:** Standardized layout utilizing stable backdrop filter properties, glowing ambient color gradients, and tailored scroll boundaries matching the primary project stack.

---

## 🛠️ Architecture & Tech Stack

This framework operates completely serverless on the client side, ensuring rapid deployment and optimal privacy.

* **UI Core Layout:** [Tailwind CSS Play Engine](https://tailwindcss.com/)
* **Vector Geometry Library:** Custom Vanilla JS Mathematical Formulations
* **Asset Libraries:** FontAwesome Pro Icons Architecture

---

## 📂 File Directory Structure

```text
ai-faq-chatbot/
│
├── index.html       
└── README.md        
