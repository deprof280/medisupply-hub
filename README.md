# MediSupply Hub

A multi-channel AI customer support and business automation system built for a simulated medical equipment and laboratory supplies company in Nigeria.

## Overview

MediSupply Hub connects customer inquiries across **Website Chat**, **Email**, and **WhatsApp** into a unified automation backend built with **n8n**, **Supabase**, and **Google Gemini**. It combines AI-powered intent classification with deterministic routing, customer matching, quotation support, and human-in-the-loop escalation.

## Repository Structure

```text
medisupply-hub/
├── website/          # Catalogue website, embedded chat UI, privacy page, and product assets
├── dashboard/        # Operations dashboard frontend (sanitized Supabase placeholders)
├── workflows/        # Exported n8n workflow JSON files
├── docs/             # Project brief, dashboard specification, and sales assistant notes
└── screenshots/      # Visual captures of the workflows and system interface
