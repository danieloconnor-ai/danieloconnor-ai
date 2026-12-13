# Daniel O’Connor

I run Pristine Carpet Solutions in London. I built the workflow our team uses to turn site surveys into quotes and show clients which areas we cleaned each day. Through HELIX London I build websites, CRM dashboards and bespoke operating systems for a small number of service businesses.

## [Try the live handover on two devices](https://juniper-handover.danieloconnor1778.workers.dev/)

A supervisor closes the atrium just as you’re about to tell the client it can reopen. What happens to the draft?

Start a session on your laptop and open the read-only link on your phone. Check the draft, run the second inspection and correct the update. Watch your phone as you publish. No sign-in needed.

I built this with Cloudflare Workers and D1. The server checks the wording against the latest inspection before publishing. Each session has a separate client link that expires after an hour.

[See the code](https://github.com/danieloconnor-ai/client-handover-portal) · [See how I tested client access](https://github.com/danieloconnor-ai/client-handover-portal/blob/main/cloud/check.cjs) · [Try the one-device portal](https://danieloconnor-ai.github.io/client-handover-portal/)

### What happens when a customer accepts yesterday’s quote?

Open the customer copy, issue a revision from the office, then try to book the job against the original price. The decision history shows exactly why the office holds or releases it.

[Try the quote desk](https://danieloconnor-ai.github.io/quote-revision-demo/) · [Inspect the Python and JavaScript tests](https://github.com/danieloconnor-ai/quote-revision-demo)

### What can you tell reception?

Write a reply using the inspection and customer notification records. Check it before and after delivery, then compare your two attempts. [Try the handover reviewer](https://danieloconnor-ai.github.io/ai-handover-reviewer/)

### What work is behind an invoice?

Sign off the last of three sites, open a client charge and trace it back to completed work. [Try HELIX Service OS](https://helix-service-os-demo.pages.dev/)

All the demos use fictional records. If your team is re-entering the same job details across several systems, tell me where that happens.

[Discuss a project with HELIX](https://helixlondon.co.uk/contact/) · [Connect on LinkedIn](https://www.linkedin.com/in/daniel-pristinecarpet/)
