# Hi, I'm Daffa Adsya

**Applied AI Engineer** by what I build, **AI-assisted developer** by how I work.

I plan and test small AI tools for businesses: assistants that answer from company documents, take bookings, or read purchase orders. I set the requirements and test the results. Claude Code, an AI coding tool, writes the code.

I'm an Information Systems student in Jakarta, Indonesia, three to four hours behind Sydney. Full case studies are on my website: https://daffaadsya.com

## Demos you can try

No login needed. Every business in them is made up.

### [Order Desk](https://order-desk-au-demo.vercel.app)

Reads emailed and PDF purchase orders for a wholesaler and checks each line against products, contract prices and stock. Approval stays locked until a person has dealt with every flag.

**Tested:** on 40 made-up orders, the AI reader got at least 101 of 105 answerable lines right in each of three runs, and every misread line was flagged. It has not read real orders yet. The sample orders in the demo were read by built-in rules, which take over when the AI doesn't answer. The code is private; ask me and I'll walk you through it.

### [Booking assistant](https://wa-cs-booking-demo.vercel.app/au) · [code](https://github.com/daffaadsya/whatsapp-booking-assistant)

Answers price questions and books jobs by chat for a Sydney plumber. Prices and free times come from the database, not the AI. When a staff member takes over the chat, the AI stops.

**Tested:** 885 automated tests. In one, 20 bookings hit the same time slot at once and exactly one gets it. The public demo is a web chat; the WhatsApp connection has only been tested with simulated messages.

### [Staff Policy Assistant](https://grounded-rag-demo-five.vercel.app) · [code](https://github.com/daffaadsya/grounded-rag)

Answers staff questions from company documents and shows the passage behind each point. Access rules sit in the database query, so the AI that writes the answer never receives a passage that person's role can't read.

**Tested:** 137 automated tests cover access rules, attempts to trick the AI, and source checks. Real use still needs staff sign-in and Word or PDF import.

## Team project

[Cinta Laundry](https://github.com/be-numba-one) is a capstone project: an online ordering app for a laundry in Depok, near Jakarta. On the [web app](https://github.com/be-numba-one/frontend) and the [API](https://github.com/be-numba-one/backend), I directed Claude Code and tested its work. Teammates built other parts.

## Tools in these projects

- **Web:** TypeScript, JavaScript, Next.js, React, REST APIs, webhooks
- **Data:** PostgreSQL, pgvector, Neon, Upstash Redis
- **AI:** RAG, embeddings, tool calling, LLM evaluation, Gemini and Groq APIs, Claude Code
- **Testing and delivery:** Vitest, Git, GitHub, Vercel

## Contact

Have one repetitive task you'd like off your plate? Tell me about it: [mdaffaadsyaai@gmail.com](mailto:mdaffaadsyaai@gmail.com) or [LinkedIn](https://www.linkedin.com/in/muhammad-daffa-adsya-alfawazi-82a762344).

I have no paid clients yet, so I start with one small piece of work at a fixed price. I'm also open to junior roles, remote or not.
