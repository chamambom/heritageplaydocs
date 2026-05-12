---
title: Architecture Overview
nav_order: 1
has_children: true
---

# Architecture Overview

This document provides a high-level overview of the HeritagePlay system architecture, including backend structure, frontend deployment, hosting environment, database design, booking action architecture, and recent platform changes. It serves as a single source of truth for how the system is built and how all components interact.

What each file does
MemberNode.vue — the visual card rendered for each person on the canvas. Drives its own border colour, avatar ring, name style, and status chip entirely from props.data (the graph node data). It has no store access — it's a pure display component. Child state is now driven by status (draft/active) after the fix.
MemberDetailPanel.vue — the slide-in right panel when you tap a node. Has store access and resolves the full ChildProfile from childProfileStore for rich child state display. Shows persona fields for active characters, connection links (spouse, parents, children), and all action buttons (Activate, Deactivate, Edit, Delete, Complete Profile etc).
FamilyTreeCanvas.vue — the Vue Flow wrapper. Renders the canvas with nodes, edges, minimap, controls, background, and the legend. Handles node clicks by finding the member in the store and calling selectMember. Also contains minimapNodeColor which colours minimap dots.
MemberPickerModal.vue — a search-and-select dialog used for linking relationships. Supports two modes: spouse (single select) and parent (max 2 select). Filters from all tree members, excludes the target member. Emits confirm with selected IDs back to FamilyTreeView.
AddMemberModal.vue — the add/edit member form. Has a relationship picker that auto-fills role, side, and generation. Handles three modes: add member, add partner, and edit. Persona fields deliberately excluded here — they're collected in CharacterSetupModal at activation time.
FamilyTreeView.vue — the page orchestrator. Owns all modal open/close state, fetches the tree on mount, handles the ?highlight query param for redirect UX, and wires all child component events to store actions.

---

![alt text](HeritagePlaySystemArchitecture.png)

## System Hosting & Deployment

### Frontend (Vue.js)
- Hosted on: **Vercel** (SPA build served over CDN)
- Uses Vue 3 + Composition API + Tailwind/DaisyUI
- Communicates with backend through REST over HTTPS
- Deployment: Automated build-and-deploy pipeline

### Backend (FastAPI)
- Hosted on: **Render**
- Provides REST APIs for authentication, bookings, services, ratings, and geo-queries
- Environment variables used for secrets and connection strings
- Deploys from `main` branch via Render’s auto-deploy

### Database
- Hosted on: **MongoDB Atlas**
- ORM: **Beanie** (with ongoing migration toward PyMongo Async)
- Includes migration scripts for schema evolution
- Access controlled through IP allowlists and app-level roles

### DNS & Networking
- Domain registered with: **CrazyDomains**
- DNS delegated to: **Cloudflare**
- Cloudflare handles:
  - DNS records  
  - SSL/TLS termination  
  - Caching & security proxy  
- Traffic flow:

User → Cloudflare → Frontend (Vue) → Backend (Render) → MongoDB Atlas


---

## Backend Project Structure

HeritagePlay uses a lightweight, modular backend structure that keeps logic clear and easy to maintain:

/routes → API endpoints (FastAPI path operations)
/schemas → Pydantic request/response models
/crud → Business logic and Beanie database operations
/models → Beanie document models


### Why This Structure Works
- Maintains clean boundaries between layers  
- Easy to scale without unnecessary complexity  
- Supports new features without architectural churn  

---
### Hosting Decisions

The application backend is hosted on Render in Singapore, the database is hosted on MongoDB Atlas in Sydney, and the frontend is deployed on Vercel’s global CDN. The platform mainly serves users in Australia and New Zealand.

Information on using Cloudflare together with Vercel

According to vercel ,

Using reverse proxies like Cloudflare will limit Vercel's traffic visibility for security measures, introduce latency that degrades performance, and create cache management issues that may affect reliability. We do not recommend using a reverse proxy in front of Vercel.

DNS 

We recommend moving to Vercel as your DNS provider. Learn more.

To find out more - https://vercel.com/kb/guide/cloudflare-with-vercel

Render 

Render has presense in singpore and in Sydney.


MongoDB 

MongoDB has presence in Singapore 

```

## Booking Action System Architecture

HeritagePlay uses a shared action model where the **backend defines rules** and the **frontend defines presentation**.

### Backend Responsibilities
The backend exposes action metadata through `get_available_booking_actions()`:

- `action_name` – internal identifier  
- `button_label` – user-facing label  
- `note` – audit log text  
- `is_critical` – marks destructive actions  

These are tied to state-machine transitions that enforce booking lifecycle rules.

### Frontend Responsibilities
The frontend uses `useBookingActions()` to apply UI metadata:

- Icons  
- Button styles  
- Confirmation modals  
- UX behaviour  

### Adding a New Action
1. **Backend:** Add new action and mapping to the state machine.  
2. **Frontend:** Optionally extend `ACTION_UI_METADATA`.  
   Defaults are applied if no UI metadata is provided.

**Backend = business rules.  
Frontend = UX.**

---

## Platform Change: Motor → PyMongo Async

MongoDB is deprecating the Motor driver. HeritagePlay is migrating to **PyMongo Async**, which is now fully async-native.

### Benefits
- Better async performance  
- Simpler integration  
- No separate async driver layer to maintain  

**Example change:**

```python
# Old
from motor.motor_asyncio import AsyncIOMotorClient

# New
from pymongo import AsyncMongoClient

This improves long-term compatibility and reduces driver fragmentation.

Working Efficiently with GenAI Tools

Share real code or logs, not summaries

Break problems into small, isolated steps

Request structured output when debugging

This reduces iteration time and improves solution accuracy.
