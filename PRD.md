# TreeView PRD

**Version 1.0 – April 2026**

## Overview

### Press Release Style Intro (Messaging Activation Matrix inspired):
Choosing your dorm shouldn’t feel like guessing.

Today, we’re launching TreeView, an AR-powered dorm exploration platform that lets students walk through dorms before they live in them. With TreeView, students can explore real dorm layouts in a Google Earth style interface, step into rooms in 360°, and even decorate their future space, all from their phone.

TreeView helps students make more confident housing decisions by turning static floor plans and outdated photos into immersive, interactive experiences.

### Mission:
Make housing decisions transparent, visual, and personalized.

### Vision:
Become the default platform universities use to showcase living spaces, extending beyond dorms into apartments, off-campus housing, and campus facilities.

### Product Overview:
TreeView is a mobile-first application that combines:
- Map-based dorm exploration (Google Earth,style navigation)
- 360° room previews
- Lightweight AR room visualization + decoration saving

Initial focus: Stanford dorms (pilot), with expansion to other universities.

## Problem / Benefit

### Current Pain Points:
- Dorm selection is based on word-of-mouth, outdated photos, or PDFs
- Students can’t visualize:
  - Room size
  - Layout
  - Lighting / space feel
- Frosh and transfers especially feel uncertain + anxious

### Benefit:
TreeView reduces uncertainty by giving students a real sense of space and control, leading to:
- Better dorm choices
- Less regret after move-in
- More excitement around housing

## Opportunity

### Why now:
- Smartphones support ARKit / ARCore + 3D rendering
- Students are already used to immersive exploration (e.g., Google Maps, Zillow 3D tours)

### Initial Opportunity (Realistic):
Start with 10–15 Stanford dorms

Capture:
- Exterior views
- 2–3 representative rooms per dorm

Target: incoming frosh + sophomores selecting housing

### TAM (Long-term):
~20M college students in the U.S.

Expand into:
- Off-campus housing
- Student apartments
- Real estate previews

### By June Goal (Class Scope):
Fully working prototype for:
- 3–5 dorms
- 1–2 room types each
- Basic decoration + save feature

## User Segments

### 1. Incoming Freshmen (Primary)
- No prior campus knowledge
- High anxiety around housing
- Needs: simple, visual, intuitive exploration

### 2. Current Students Selecting Housing
- More context but still uncertain about specific dorms
- Wants to compare options quickly

### 3. Parents (Secondary)
- Care about safety, space, and comfort
- Likely passive users

## Core Use Cases (What We Will Nail)

- “What does this dorm actually look like?”
- “How big is a typical room?”
- “Where would my bed/desk go?”
- “Which dorm should I choose?”

## Value Proposition / Differentiators

### 1. Google Earth–Style Dorm Exploration
- Navigate dorms spatially, not through lists
- Makes campus feel intuitive

### 2. Real 360° Room Views
- Not staged marketing photos
- Real student rooms → higher trust

### 3. Interactive Room Personalization
- Drag-and-drop furniture/decor
- Save layouts → “my future room”

## Why Better Than Alternatives

| Current Option | Limitation | TreeView Advantage |
|---|---|---|
| PDFs / floor plans | Hard to visualize | Fully immersive |
| Google Images | Inconsistent, outdated | Structured + verified |
| Campus tours | Limited access | On-demand, anytime |

## Functional Requirements

### High-Level Features
- Dorm Map Navigation
- 360° Room Viewing
- Room Decoration + Save
- Basic Dorm Info Overlay

### Feature Table

| Functionality | Freshmen | Current Students | User Story | Priority |
|---|---|---|---|---|
| Map-based dorm browsing | Yes | Yes | “I want to explore dorms spatially” | Must |
| 360° room viewing | Yes | Yes | “I want to see inside rooms” | Must |
| Room decoration | Yes | Yes | “I want to visualize my setup” | Should |
| Save/share room designs | Yes | Yes | “I want to revisit my design” | Should |
| Dorm info (location, type) | Yes | Yes | “I want context while exploring” | Must |

## Feature Breakdown

### Feature 1: Dorm Map Navigation (MVP)
Users can explore dorms via a map interface.

**What it does:**
- Displays campus map with dorm pins
- Tap → zoom into dorm
- Smooth transitions (Google Earth–like feel)

**Why it matters:**
Makes browsing intuitive and engaging

**Priority:** Must-have

#### Feature 1.1
- Basic map (Mapbox / Apple Maps)
- Dorm markers with preview cards

### Feature 2: 360° Room Viewing (MVP CORE)
Users can view real rooms in immersive 360°.

**What it does:**
- Tap dorm → select room type
- Enter 360° panoramic viewer
- Look around via swipe or gyro

**Why it matters:**
Core value: understanding space

**Priority:** Must-have

#### Feature 2.1
- Use iPhone panoramic capture or Insta360 camera
- WebGL / Three.js or native viewer

### Feature 3: Room Decoration (LIGHT AR)
Users can place virtual furniture in rooms.

**What it does:**
- Add items (bed, desk, posters)
- Drag + position in room

**Why it matters:**
Personalization → emotional engagement

**Scope constraint (important):**
NOT full physics-based AR

Use 2D overlays or anchored objects in 360° view

**Priority:** Should-have

#### Feature 3.1
- Predefined furniture set
- Save layout state

### Feature 4: Save & Revisit Designs

**What it does:**
- Save decorated room
- Return later

**Why it matters:**
Encourages repeat usage

**Priority:** Should-have

### Feature 5: Dorm Info Overlay

**What it does:**
Shows:
- Room type
- Approx size
- Number of roommates

**Priority:** Must-have

### Feature 6: User Photo Submission

**What it does:**
- Lets students submit photos of their room
- Sends photos for review before they appear on the website

**Why it matters:**
Helps TreeView grow with real student content

**Priority:** Should-have

#### Feature 6.1
- Simple photo upload form
- Basic approval flow before publishing