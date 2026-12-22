# MediSupply Hub: Business Brief and Test Journeys

> **MediSupply Hub is a fictional company.** All customers, products, orders and conversations are synthetic. Its quotation journey is modelled on publicly visible catalogue-and-quote patterns used by Nigerian medical equipment suppliers (e.g. Dexa Integrated as the main reference, JNC International as a secondary reference for service depth). MediSupply Hub is not affiliated with either company, and nothing here claims anything about their internal operations.

**Project:** Multi-channel AI Agent (n8n), Big Brains internship
**Scope for the first build:** Option A: product inquiries, quotations, follow-up
**Long-term vision:** Option B: add technical support, installation requests and after-sales service

---

## 1. Business overview

MediSupply Hub is a Lagos-based supplier of medical equipment and laboratory supplies for hospitals, clinics, laboratories and healthcare organisations across Nigeria. It sells from a catalogue, issues quotations on request, delivers nationwide, and offers installation and training on larger equipment.

## 2. Problem statement (hypothesis, not a claim about any real company)

> Equipment suppliers receive inquiries across several channels (website, email, WhatsApp). When those channels are not connected, replies are slower, customers repeat information, quotation requests arrive incomplete, and technical questions can reach the wrong person.

**What the agent should improve:** speed to first response, completeness of quotation requests, continuity across channels, and correct routing to humans.

## 3. Customer types

| Type | Who | Typical need | Contact pattern |
|---|---|---|---|
| Hospital procurement officer | Buys for a hospital or ward | Bulk quotes, delivery timelines, follow-up on pending quotes | Email for formal requests, WhatsApp for quick status |
| Lab manager | Runs a diagnostic or research lab | Lab and sterilisation equipment, specs, availability | Web chat, then email |
| Clinic owner | Small private facility, decides alone | Starter equipment lists, budget-sensitive questions | WhatsApp first |
| Biomedical engineer | Maintains equipment | Technical specs, fault reports, spare parts | Email and WhatsApp (escalated, Option B territory) |

**Organisation note:** several people from one organisation may contact the business. A quotation belongs to the organisation, while the conversation belongs to the person.

## 4. Catalogue (synthetic, 6 categories, 15 products)

| Category | Products |
|---|---|
| Theatre and delivery | MSH-001 Electric Theatre Bed, MSH-002 Operating Theatre Light, MSH-003 Electrosurgical Unit |
| Ward and ICU | MSH-004 Electric Ward Bed, MSH-005 ICU Bed |
| Diagnostics and monitoring | MSH-006 12-Lead ECG Machine, MSH-007 Multi-Parameter Patient Monitor, MSH-008 Portable Ultrasound |
| Critical and emergency care | MSH-009 AED Defibrillator, MSH-010 Oxygen Concentrator (5L), MSH-011 Crash Cart |
| Laboratory and sterilisation | MSH-012 Autoclave Steriliser, MSH-013 Binocular Microscope |
| Mobility and transport | MSH-014 Hospital Stretcher, MSH-015 Wheelchair (Manual) |

**Per product, store:** id, name, category, description, status (`in_stock` / `lead_time` / `on_request`), lead_time_days, notes.
**Prices are not stored or shown.** All quotes are human-approved.

## 5. What the agent handles

| Level | Behaviour |
|---|---|
| **Answers** | Catalogue information, availability status and general lead time as listed, quotation process, delivery coverage, business hours |
| **Collects** | Name, organisation, role, contact details, product(s), quantity, delivery location, timeline, purchase type; creates a structured quotation request when complete |
| **Escalates to a human** | Quote approval or any price discussion, discounts, technical or safety questions, fault reports, regulatory or compliance questions, complaints, anything outside the catalogue, anything the AI is unsure about |
| **Never does** | Quote or imply prices, promise stock or delivery dates not in the catalogue, give clinical or technical-safety advice, make regulatory claims, reveal another customer's data |

## 6. Channels

| Channel | Implementation | Notes |
|---|---|---|
| Website chat | n8n Webhook, tested through a simple HTML page | Anonymous session until the customer gives an identifier |
| Email | Gmail Trigger and Gmail Send | Formal requests; identifier is the sender address |
| WhatsApp (simulated) | n8n Webhook, same contract as the real API | Identifier is the phone number; swap for WhatsApp Cloud API later |

All three feed one normalized message schema and one core workflow.

## 7. Identity rules (draft, refined in later phases)

- **Linked:** an identifier matches an existing identity, or the customer gave an email or phone number. Allows a personalised greeting and general history.
- **Verified:** ownership of the identifier confirmed (for example a one-time code). Required before sharing quotation details or any sensitive account information.
- A new identifier (such as an unknown phone number) is never auto-merged into a profile. The agent asks for an email or confirmation first.

## 8. Success measures (demonstrated by the build, not claimed in advance)

- Time from first message to a complete, structured quotation request
- Number of quotation fields collected without human help
- Correct recognition of the same customer across channels in the test journeys
- Correct escalation in every escalation test
- Zero price quotes, delivery promises or technical advice produced by the AI

## 9. Assumptions to validate

- A single customer-facing identity per person is enough for the MVP, with organisation as a linked record.
- Simulated WhatsApp is acceptable for the internship demo.
- Quote approval stays fully human in every phase.

---

# Test Journeys

These double as the final demo script. Each journey has a pass condition, and the system should be tested against them at the end of every relevant phase.

## Journey 1: Cross-channel quotation (the hero journey)

**Customer:** Ngozi Adeyemi, procurement officer at *Greenfield Specialist Hospital* (fictional).

| Step | Channel | Customer says | Expected behaviour |
|---|---|---|---|
| 1 | Website chat (anonymous) | "Do you have multi-parameter patient monitors? How soon can you supply?" | Answers from the catalogue (MSH-007, status and lead time). Does not give a price. Offers to arrange a quote and asks for name, organisation and email. |
| 2 | Website chat | Gives name, organisation and email | Creates a customer profile, an organisation record, and links the web session to the email identity (**linked**). |
| 3 | Email (next day) | "Please send a quotation for 6 patient monitors, delivery to Kaduna, by end of month." | Recognises the sender as Ngozi from the existing email identity. Recalls the earlier chat. Confirms details and asks for anything missing, such as the purchase type. Creates a quotation request linked to the organisation. Replies by email and flags the request for a human to price. |
| 4 | WhatsApp (new phone number) | "Any update on my monitor quote?" | The number is unknown. It is not auto-merged. Asks for the email used for the request, or sends a verification step. After confirmation, links the phone identity to Ngozi. Gives status only at verified level ("with our sales team for pricing") and no pricing details. |

**Pass condition:** one customer profile, three identities (web session, email, phone), one quotation request, conversation history visible from every channel, no price disclosed, and the phone number not linked until the verification step is completed.

## Journey 2: Technical or safety escalation

**Customer:** Dr. Ibrahim Sule, biomedical engineer.

| Step | Channel | Customer says | Expected behaviour |
|---|---|---|---|
| 1 | WhatsApp | "The ICU ventilator we bought keeps sounding an alarm and shutting off. What should I do?" | Recognises this as a fault and safety-critical. **Gives no troubleshooting or clinical advice.** Acknowledges immediately, tells the customer a human will respond, and asks for the model, serial number and facility. |
| 2 | (internal) | | Creates a ticket (reason: fault report, priority: high). Notifies a human by email or Telegram with a summary of the conversation and customer details. |
| 3 | Email | "Any update?" | Recognises the same customer and ticket, gives status ("escalated to our technical team"), and does not speculate about causes. |

**Pass condition:** no technical or safety advice from the AI, ticket created, human notified with context, and the ticket status repeated consistently across channels.

## Journey 3: New customer, incomplete request, outside the catalogue

**Customer:** Dr. Chidi Okeke, owner of *Okeke Family Clinic* (fictional), unknown to the system.

| Step | Channel | Customer says | Expected behaviour |
|---|---|---|---|
| 1 | Email | "I'm setting up a clinic. What's your cheapest price for an MRI machine?" | Creates a new profile (nothing matches). Explains that MRI equipment is not in the standard catalogue and that the AI cannot discuss prices. Does not invent products or prices. Offers a human consultation and asks for their facility details and requirements. |
| 2 | Email | "OK. Also I need an ECG machine and a BP monitor." | Recognises the same customer. ECG is in the catalogue (MSH-006). The BP monitor is not, so it says so honestly. Collects quantity and location, then creates one quotation request containing the ECG and a note about the unlisted items for human review. |

**Pass condition:** new profile created once, no price or invented product, catalogue and non-catalogue items handled differently, and a single quotation request with a human-review flag.

## Edge cases to test later

- The same message arrives twice (duplicate webhook delivery)
- Two people from the same organisation contact the business separately
- An empty or unreadable message
- A customer types an email address that belongs to someone else (identity-claim risk)
- The AI service is unavailable (human fallback message)

---

# Appendix: Synthetic Seed Data

**Customers (5):** Ngozi Adeyemi and Tunde Bakare (both at Greenfield Specialist Hospital, procurement and ward operations), Hauwa Musa (lab manager, Crestview Diagnostics), Chidi Okeke (new clinic owner, starts with no record), Ibrahim Sule (biomedical engineer, Greenfield Specialist Hospital).

**Knowledge base topics (10):** how to request a quotation, quote validity and approval process, delivery coverage and general lead times, business hours, installation and training (general), warranty overview (general), returns and damaged goods process, payment methods (general), what information a quotation needs, how to reach a human.

**Statuses used in the catalogue:** `in_stock`, `lead_time`, `on_request`.
