<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./night.svg">
  <img src="./day.svg" width="100%" alt="Arthur Pan · AI Engineer · Incoming CMU MSAII · Prev. Researcher @ Stanford">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/arthur-gpan/">LinkedIn ↗</a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=wWtsZNwAAAAJ&amp;hl=en">Google Scholar ↗</a>
</p>

I’m Arthur, an **AI Engineer** at [Linden.ai](https://www.matterassurance.com/). I mainly work on AI Agents and AI Infra that aim to make the world a better place.

In September 2027, I’ll start my [M.S. in Artificial Intelligence and Innovation](https://lti.cmu.edu/academics/masters-programs/msaii) at **Carnegie Mellon University**. Previously, I obtained my Bachelor's degree in Electronics and Computer Science with First Class Honours at the University of Edinburgh. I also worked as a software development and research assistant at [Stanford EduNLP](https://edunlp.stanford.edu/) and at Stanford Domingue Psychometrics Lab.

## Work experience

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./work-night.svg">
  <img src="./work-day.svg" alt="Arthur Pan’s six roles in AI engineering, software development and research, from Stanford in 2024 to Linden.ai today." width="100%">
</picture>

<details>
<summary>Read as text</summary>

**Linden.ai** · Oct 2026 – Present  
*AI Engineer*  
Built hybrid search for an AI audit assistant. The evidence hit rate rose from 69% to 89%, and query time fell from about 153 seconds to 5.8 seconds.

**Transnode.ai** · Jun 2026 – Sep 2026  
*AI Engineer Intern*  
Combined Document AI and Gemini to verify identity documents. The system automatically cleared 71% of submissions and cut false rejections by 30%.

**GBase General Technology** · Feb 2026 – May 2026  
*Software Development Engineer Intern*  
Built 13 RESTful APIs for customer support and tested an Oracle-to-PostgreSQL migration covering about 200 tables and 50 stored procedures.

**Sserly Software** · Oct 2025 – Jan 2026  
*Software Development Engineer Intern*  
Built search, booking, and Stripe payments for TutorMesh. Added safeguards to prevent double bookings and duplicate charges when requests were retried.

**Stanford University · IDEAL Lab** · Sep 2024 – Apr 2025  
*Software Development & Research Assistant*  
Built a Socratic tutor with five specialized agents. It routed questions between a fine-tuned Qwen model and a commercial model based on task complexity.

**Stanford University · EduNLP Lab** · Aug 2024 – May 2025  
*Software Development & Research Assistant*  
Co-developed EduCoder for classroom transcript annotation and deployed a model to predict whether teachers would build on students’ ideas.

</details>

## Selected projects

**Multi-session agent serving**  
I use vLLM to run many agent sessions in parallel. To avoid reprocessing long conversations, the system favors workers that already have the relevant context cached.

**Multimodal document RAG**  
My retrieval system uses page layout to find related text, tables, and figures together. This helps answer questions where the numbers are in a table and the explanation is in the surrounding text.

**Self-improving tool-use agent**  
The agent reviews its past runs to pinpoint where tool use went wrong. It groups recurring mistakes and revises its own instructions to avoid repeating them.

## Selected research

[EduCoder](https://aclanthology.org/2026.acl-demo.59/) · Stanford EduNLP · ACL 2026 System Demonstrations  
I helped build an open-source tool for annotating classroom conversations. Concurrent editing cut annotation turnaround time by **60%**.

[When does running an LLM in-house pay off?](https://arxiv.org/abs/2509.18101) · CMU · First author · IEEE Big Data 2025  
We developed a framework for comparing the cost of hosting open-source models with commercial LLM subscriptions.

[Item Response Warehouse (IRW)](https://itemresponsewarehouse.org/) · Stanford Domingue Psychometrics Lab · Behavior Research Methods 2025  
I contributed to the development of an open-source research platform aggregating **900+ datasets and over 2 billion item responses**, enabling researchers to benchmark psychometric models and conduct large-scale educational data analysis.

`Python` `TypeScript` `Java` `PyTorch` `FastAPI` `Next.js` `PostgreSQL`
