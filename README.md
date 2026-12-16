# Larkfield Credit: Vertex AI Governance Gap Analysis

A board paper advising a fictional Irish lender whether, and on what conditions, it can launch two AI tools built on Google Cloud's Vertex AI platform. It tests Google's own contract terms and security framework against the EU AI Act and the GDPR, and sets out what Google covers and what remains the lender's responsibility.

**[Read the full paper](Larkfield_Credit_Vertex_AI_Governance_Gap_Analysis.pdf)** (PDF, 10 pages)

I'm happy to take anyone through the paper, particularly why the lender ends up as the provider of its own credit tool. [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a)

## The scenario

Larkfield Credit DAC is a fictional consumer lender in Dublin, regulated by the Central Bank of Ireland. It plans to launch two tools in Q2 2027, using Google's Gemini models hosted in the EU:

- **Ask Lark**, a website chatbot that answers questions about loan products.
- **Underwriter Assist**, a tool that reads applicants' bank statements and payslips and suggests a risk band for the underwriter who decides the application.

The Board asks three questions: can these tools launch in Q2 2027, what must be true first, and what does Google take care of versus what remains Larkfield's responsibility?

## What the paper finds

Ask Lark can launch, with conditions. It has transparency duties under Article 50 of the AI Act and must not give personalised answers about eligibility.

Underwriter Assist is different. It is a high-risk system under Annex III, point 5(b), and Larkfield is legally its provider, not just a user of Google's product. On current plans, the Q2 2027 date is at risk.

Google's terms are sound, but most of the protection depends on settings the customer has to switch on. The liability cap, the remedy for subprocessor changes and prompt logging under the standard online terms still need practical answers.

The serious gaps are Larkfield's own: sensitive data in bank statements (GDPR Article 9), lawful and tested training data, human oversight that would survive *SCHUFA*, protection against doctored documents, and independent validation.

The high-risk rules apply from 2 December 2027. Launching before then may defer them, but the paper recommends building to the high-risk standard anyway.

## What the paper contains

| Section | Content |
| --- | --- |
| 1 to 2 | Background and bottom line, with the decisions needed from the Board |
| 3 | Legal classification of both tools under the AI Act and the GDPR |
| 4 | Risk rating method |
| 5 | Larkfield's contract position with Google |
| 6 | The five most serious control gaps, with owners, fixes and residual risk |
| 7 to 8 | Timeline and eleven recommendations with owners and deadlines |
| 9 | Sign-off and record of outcomes |
| Appendix | Implementation requirements, each with owner, evidence and legal basis |

## Method

- **Risk ratings** use the likelihood and severity scales in the Data Protection Commission's [Sample DPIA Template](https://dataprotection.ie/sites/default/files/uploads/2024-11/Sample-DPIA-Template-EN.pdf). Each risk is rated before and after the recommended measures.
- **Fundamental rights points** follow the structure of the European Commission's draft template for fundamental rights impact assessments under Article 27(5) of the AI Act (November 2026).
- **Google's position** is taken from its published terms and guidance, not assumed.

## Sources

**Law**

- [EU AI Act, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), as amended by the Digital Omnibus on AI
- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- CJEU, Case C-634/21 *SCHUFA Holding* (2023) and Case C-203/22 *Dun & Bradstreet Austria* (2025)
- Consumer Credit Directive (EU) 2023/2225
- Central Bank of Ireland, Cross-Industry Guidance on Outsourcing

**Google**

- [Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-terms)
- [Google Cloud Platform Terms of Service](https://cloud.google.com/terms)
- [Implementing SAIF Controls in Google Cloud](https://services.google.com/fh/files/misc/ociso_2025_saif_cloud_paper.pdf)
- [Delivering Trusted and Secure AI](https://services.google.com/fh/files/misc/ociso-ai-trust-paper-v2.pdf)
- [Gemini data governance and zero data retention](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance)

## Limits

Larkfield Credit is fictional. The law and Google's terms reflect the position as of December 2026 and will change. This is a portfolio case study, not legal advice.

## Credits

With thanks to [Abiodun Oyetomi](https://github.com/Oyetomi), agentic systems and product engineer, for the document's design and technical review.

## Questions

If you advise lenders on AI and read any of this differently, I'd be glad to hear from you on [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a).

Adaeze Udebuana, Barrister-at-Law (Nigeria), CIPP/E, AIGP
