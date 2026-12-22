# DASHBOARD_SPEC.md: MediSupply Hub Operations Dashboard

Version 1.0. This file is the build specification for VS Code Copilot. Build one section at a time, and test each section before starting the next.

---

## 1. Purpose

A company-facing dashboard that shows:

1. Whether the system is working right now
2. Whether any customer is waiting for a human
3. How much conversation volume arrives, by channel
4. Demand trends (hourly, daily, weekly) and whether they are rising or falling
5. Quality signals from the AI (intent mix, knowledge gaps)

The dashboard is for internal staff only. It is not public.

---

## 2. Scope

**In scope**
- Login for admin-created staff accounts
- Role-based access (admin, sales agent, viewer)
- Four panels: Health, Volume, People (open cases), Demand trends
- Auto-refresh every 60 seconds
- Masked personal data, with audit logging of reveals
- 12 months of retained data

**Out of scope for version 1**
- Editing customers, cases or products from the dashboard
- Sending messages from the dashboard
- Public access or self-sign-up
- Native mobile app (the page must be mobile-friendly, but it is a web page)

---

## 3. Architecture

```
Browser (dashboard.html on Cloudflare Pages)
   │  signs in with Supabase Auth (publishable key only)
   │  reads read-only views (Row Level Security enforced)
   ▼
Supabase (Postgres)
   ├─ views: dash_health, dash_volume, dash_open_cases,
   │         dash_hourly, dash_daily, dash_weekly, dash_intents, dash_gaps
   ├─ tables: staff_profiles, audit_log, system_heartbeat, system_errors
   └─ existing tables: customers, conversations, outbox, escalations, products, knowledge_entries
          ▲
          │  writes heartbeat every minute, writes errors on failure
n8n (laptop for now, always-on host later)
   ├─ Heartbeat workflow (every minute)
   └─ Error workflow (runs when any workflow fails)
```

**Key rule:** the browser never receives the Supabase secret key. Only the publishable key is in the page. Row Level Security decides what each signed-in user can read.

---

## 4. Roles and access

| Role | Can see | Cannot see |
|---|---|---|
| **Admin** | Everything, including full names and phone numbers, and the audit log | Nothing is hidden |
| **Sales agent** | Health, volume, trends, open cases with names and masked phone numbers, recent conversations | Audit log, system errors detail |
| **Viewer** | Health, volume, trends, counts and customer IDs only | Names, phone numbers, message text, audit log |

Rules:
- Accounts are created by an admin. There is no self-sign-up.
- Every role is enforced in Supabase Row Level Security and in the views. Hiding buttons in the page is not security.
- Phone numbers are masked by default, for example `+234 80* *** 2233`. Revealing a full number requires a click, and the click is written to `audit_log`.
- Message text in the recent-conversations table shows only the first 60 characters. The full text is available to admins only.

---

## 5. Data retention

- Conversations, outbox rows and cases are kept for **12 months**.
- A scheduled n8n job deletes rows older than 12 months, and writes a summary line to `audit_log`.
- A customer's data can be deleted on request. Deletion removes the customer record, their conversations, outbox rows and cases, and is logged.

---

## 6. Screen layout

One screen. Health at the top, because it is checked first.

| Row | Panel | Section in this spec |
|---|---|---|
| 1 | Health | Section 7 |
| 2 | Volume today | Section 8 |
| 3 | People: open cases | Section 9 |
| 4 | Demand trends | Section 10 |
| 5 | AI quality | Section 11 |

The page must work on a phone. Stack the tiles in one column below 700 px wide.

---

## 7. Section 1: Health panel

**Tiles**

| Tile | Shows | Source |
|---|---|---|
| n8n | Online, if the last heartbeat is under 3 minutes old. Otherwise "Offline or unreachable". | `system_heartbeat` |
| Database | Online if the page can read `dash_health` | Page request result |
| WhatsApp | Last successful outbound send is under 24 hours old, or "No recent sends" | `outbox` where channel = whatsapp |
| Email | Last successful email send, plus whether Gmail is connected | `outbox` where channel = email, and `system_heartbeat` |
| Failed workflow runs (24h) | Count | `system_errors` where created_at > now() - 24h |
| Failed sends (24h) | Count of `outbox.status = 'failed'` | `outbox` |
| Gemini quota | "OK" or "Limit reached", set by the error workflow when a 429 is seen | `system_errors` |

**Rules**
- If the page cannot reach the database, every tile shows "Data source unreachable". It must never show stale numbers as current.
- Each tile shows "Last checked: HH:MM" from the time of the page request.

**Build test:** turn off Docker. Within 3 minutes the n8n tile must show offline.

---

## 8. Section 2: Volume today

**Tiles**

| Tile | Shows | Source |
|---|---|---|
| Conversations today, by channel | Three counts: web, email, WhatsApp | `dash_volume` |
| Open conversations (last 24h) | Distinct customers who messaged in the last 24 hours | `dash_volume` |
| Active web visitors today | Distinct web session IDs today | `dash_volume` |
| Messages per hour (today) | Line chart, one line per channel | `dash_hourly` |

**Rules**
- "Active web visitors" counts distinct web sessions. It does not count people, because one person can open several sessions.
- Customers who opened the chat but sent no message are not counted. State this in the tooltip.

**Build test:** send three messages from the website and one from WhatsApp. The counts must rise by exactly those amounts.

---

## 9. Section 3: People, open cases

**Tiles**

| Tile | Shows | Source |
|---|---|---|
| Open cases | Count | `dash_open_cases` |
| Oldest open case | Age in hours, highlighted amber after 4 hours, red after 24 hours | `dash_open_cases` |
| Escalations by category | Bar chart: complaint, sensitive, safety_technical, explicit_request, repeated_failure, complex, follow_up, system_error | `dash_open_cases` |
| Open cases table | Case ID, customer (name for admin and sales agent, customer ID for viewer), category, urgency, first channel, age | `dash_open_cases` |
| Notification status | Count of sent, sent_backup, failed (last 7 days) | `escalations` |

**Rules**
- Cases are sorted by urgency, then age, oldest first.
- Viewers see the customer ID only.
- Names are shown as stored. Phone numbers are masked.

**Build test:** open a case with a test message. It must appear within 60 seconds, and the age must count up.

---

## 10. Section 4: Demand trends

This section answers: when do customers write, and is demand rising or falling?

**Panels**

| Panel | Chart type | Source | Notes |
|---|---|---|---|
| Hourly pattern | Heatmap: hour (0 to 23) down the side, weekday across the top, colour = message count | `dash_hourly` | Last 8 weeks, averaged per weekday and hour |
| Daily trend | Line chart, one line per channel, plus a dotted 7-day average line | `dash_daily` | Last 90 days |
| Weekly volume | Column chart, one column per week, with % change from the previous week printed above each column | `dash_weekly` | Last 52 weeks |
| Channel share | 100% stacked column per week | `dash_weekly` | Shows how the channel mix changes |
| Headline summary | Three big numbers with arrows: this week vs last week, this day vs same day last week, this hour vs the usual hour | `dash_weekly`, `dash_daily`, `dash_hourly` | Shows "Not enough data" when a period has fewer than 20 messages |

**Rules**
- Compare like with like: a Monday against the previous Monday, not against a Saturday.
- Show "Not enough data" for any comparison where either period has fewer than 20 messages. Do not show a percentage for it.
- Holidays are listed in a `holidays` table and marked on the daily line. A holiday dip is not an alert.
- The percentage change formula is `(this period − last period) / last period × 100`, rounded to a whole number. If last period is zero, show "New" instead of a percentage.
- All times are shown in West Africa Time (UTC+1). Store everything in UTC.

**Build test:** insert 25 test messages on one day and 10 on the same weekday the week before. The summary must show an increase of 150% and the daily line must show both points.

---

## 11. Section 5: AI quality

**Tiles**

| Tile | Shows | Source |
|---|---|---|
| Intent mix | Donut chart: product_inquiry, pricing, technical_support, order_information, complaint, appointment, general_question, human_assistance | `dash_intents` (last 30 days) |
| Holding replies vs AI replies | Two counts. Holding replies are those with reply_source = 'held'. | `conversations.reply_data` |
| Knowledge gaps | Top 10 questions where the AI listed something as unanswered, with the count | `dash_gaps` (last 30 days) |
| Recent conversations | Last 20 messages: time, channel, customer (per role rules), first 60 characters of the message, reply status | `dash_recent` |

**Rules**
- Knowledge gaps are for improving the knowledge base. Show the question text, not the customer's name.
- Recent conversations follow the role rules in section 4.

**Build test:** send a question that is not in the knowledge base (for example "Do you sell MRI machines?"). It must appear in knowledge gaps within 5 minutes.

---

## 12. Data views (Supabase)

Create these as read-only views. Each view must return only the columns the role is allowed to see. Names and phone numbers are never exposed to the viewer role.

```sql
-- Health: latest heartbeat and recent error counts
create or replace view dash_health as
select
  (select max(created_at) from system_heartbeat) as last_heartbeat,
  (select count(*) from system_errors where created_at > now() - interval '24 hours') as failed_runs_24h,
  (select count(*) from outbox where status = 'failed' and created_at > now() - interval '24 hours') as failed_sends_24h,
  (select max(sent_at) from outbox where channel = 'whatsapp' and status = 'sent') as last_whatsapp_send,
  (select max(sent_at) from outbox where channel = 'email' and status = 'sent') as last_email_send;

-- Volume today, by channel
create or replace view dash_volume as
select
  channel,
  count(*) as messages_today,
  count(distinct customer_id) as customers_today,
  count(distinct case when channel = 'web' then channel_meta->>'session_id' end) as web_sessions_today
from conversations
where received_at >= date_trunc('day', now() at time zone 'Africa/Lagos') at time zone 'Africa/Lagos'
group by channel;

-- Open cases (admin and sales agent see customer name; viewer role uses dash_open_cases_viewer)
create or replace view dash_open_cases as
select
  e.case_id,
  c.name as customer_name,
  c.phone,
  e.category,
  e.urgency,
  e.first_channel,
  e.created_at,
  extract(epoch from (now() - e.created_at)) / 3600 as age_hours
from escalations e
join customers c on c.customer_id = e.customer_id
where e.status = 'open';

-- Hourly pattern, last 8 weeks, averaged per weekday and hour
create or replace view dash_hourly as
select
  extract(isodow from received_at at time zone 'Africa/Lagos') as weekday,
  extract(hour from received_at at time zone 'Africa/Lagos') as hour,
  channel,
  count(*) / 8.0 as avg_messages
from conversations
where received_at > now() - interval '8 weeks'
group by 1, 2, 3;

-- Daily counts, last 90 days, by channel
create or replace view dash_daily as
select
  (received_at at time zone 'Africa/Lagos')::date as day,
  channel,
  count(*) as messages
from conversations
where received_at > now() - interval '90 days'
group by 1, 2;

-- Weekly counts, last 52 weeks, with change from the previous week
create or replace view dash_weekly as
with weekly as (
  select
    date_trunc('week', received_at at time zone 'Africa/Lagos') as week_start,
    channel,
    count(*) as messages
  from conversations
  where received_at > now() - interval '52 weeks'
  group by 1, 2
)
select
  week_start,
  channel,
  messages,
  lag(messages) over (partition by channel order by week_start) as previous_week_messages
from weekly;

-- Intent mix, last 30 days
create or replace view dash_intents as
select intent, count(*) as messages
from conversations
where received_at > now() - interval '30 days' and intent is not null
group by intent;

-- Knowledge gaps: questions the AI could not answer, last 30 days
create or replace view dash_gaps as
select
  left(c.message, 120) as question,
  count(*) as times_asked
from conversations c
where c.reply_data->'unanswered' is not null
  and jsonb_array_length(c.reply_data->'unanswered') > 0
  and c.received_at > now() - interval '30 days'
group by 1
order by times_asked desc
limit 10;
```

**Note:** the views in this file are a starting point. Copilot must test each one against the live tables before the page uses it. Check the column names in your `conversations` table first, because `channel_meta` and `reply_data` are JSON fields.

---

## 13. Supporting tables (to create)

```sql
create table if not exists system_heartbeat (
  id bigserial primary key,
  created_at timestamptz not null default now()
);

create table if not exists system_errors (
  id bigserial primary key,
  workflow_name text,
  node_name text,
  error_message text,
  created_at timestamptz not null default now()
);

create table if not exists staff_profiles (
  user_id uuid primary key references auth.users(id),
  full_name text,
  role text not null check (role in ('admin', 'sales_agent', 'viewer'))
);

create table if not exists audit_log (
  id bigserial primary key,
  user_id uuid,
  action text not null,
  detail text,
  created_at timestamptz not null default now()
);

create table if not exists holidays (
  holiday_date date primary key,
  name text not null
);

alter table system_heartbeat enable row level security;
alter table system_errors enable row level security;
alter table staff_profiles enable row level security;
alter table audit_log enable row level security;
alter table holidays enable row level security;
```

---

## 14. Row Level Security rules

Every view and table must be checked against these rules before the dashboard goes live.

| Object | Admin | Sales agent | Viewer |
|---|---|---|---|
| `dash_health`, `dash_volume`, `dash_hourly`, `dash_daily`, `dash_weekly`, `dash_intents`, `dash_gaps` | Read | Read | Read |
| `dash_open_cases` (names and phones) | Read | Read (masked phone) | No access. Use a viewer view with no names or phones. |
| `audit_log` | Read | No access | No access |
| `system_errors` | Read | Read (summary only) | Read (count only) |
| `staff_profiles` | Read own row | Read own row | Read own row |
| Write to any dashboard table | Service role only (from n8n) | Service role only | Service role only |

**Test before go-live:** log in as each role and try to read a name, a phone number and the audit log. Each attempt must match the table above. Keep a record of these tests.

---

## 15. Authentication

- Use **Supabase Auth**, email and password, with accounts created by an admin in the Supabase dashboard (Authentication → Users → Invite).
- Enable MFA for admin accounts if available on the plan.
- Sessions expire after 8 hours of inactivity.
- The login page has one form and no sign-up link.

---

## 16. Privacy and compliance

- The public chat page must state what is collected (name, email, phone, the message) and why (to answer the enquiry), with a link to the privacy notice.
- Nigeria Data Protection Act 2023 applies to personal data in this system. Before a real launch, a data protection adviser must review the privacy notice, the retention period and the deletion process.
- Deletion requests are handled by an admin. The deletion is logged.

---

## 17. Refresh and performance

- The page refreshes every 60 seconds. It must show "Last updated: HH:MM:SS" at the top.
- Each section loads independently. If one view fails, only that section shows an error.
- Views must return within 2 seconds. If a view is slower, add an index on `conversations (received_at, channel)` before changing the view.

---

## 18. Build order for Copilot

1. Create the supporting tables and RLS rules (section 13 and 14).
2. Create the health views and the heartbeat workflow. Test that the n8n tile goes offline when Docker stops.
3. Build the login page and the health panel. Test login for each role.
4. Build the volume panel. Test the counts against the test messages.
5. Build the people panel. Test that a new case appears within 60 seconds.
6. Build the demand trend panel. Test with the inserted sample data.
7. Build the AI quality panel. Test the knowledge gap rule.
8. Run the role tests in section 14 and record the results.

---

## 19. Definition of done

- All five sections work for all three roles, as specified.
- Every build test in this file has been run and passed.
- No secret key appears in any file served to the browser. Check by viewing the page source.
- Audit log records every reveal of a full phone number.
- The page works on a phone and on a desktop.
- A short user guide (one page) explains how to read each panel.

---

## 20. Known limits (state these to the company)

- While n8n runs on a laptop, the n8n tile will show offline whenever the laptop is off.
- Anonymous web visitors create a customer record only when they send a message. Visitors who open the chat and leave are not counted.
- The AI's intent and unanswered-question data depend on the AI's own labelling. It is useful for trends, but not a perfect measure of quality.
- Holidays must be entered manually.
