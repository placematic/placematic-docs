# Placematic Developer Hub

> Practical implementation guidance for HERE Location Services.

Source for **https://docs.placematic.com**.

This is not a copy of the official HERE documentation. It is the missing layer between the HERE API reference and a working production deployment — how to choose the right service, architect it, migrate onto it, and run it at scale without the mistakes that only surface after launch.

The official HERE docs cover endpoints, parameters, schemas, and authentication. This hub covers everything around them: which HERE service actually fits your problem, the architecture decisions that determine whether a location platform survives scale, migration from Google Maps, cost optimization, and the engineering trade-offs teams learn the expensive way.

---

## Audience

Written for people making build decisions, not for beginners:

- CTOs and software architects
- Engineering managers and senior developers
- Product teams
- SaaS founders building location features

---

## Structure

The hub is organized into five sections, mirroring the site navigation.

### 🚀 Getting Started
Platform overview, authentication, pricing, and how to choose the right HERE APIs for a given use case. The concepts you need settled before you write the first request.

### 📚 Guides
Implementation guides for individual HERE services — Routing, Truck Routing, EV Routing, Matrix, Geocoding & Search, Maps, Tour Planning, Isolines, Route Matching, Batch, and migrating from Google Maps. Each guide focuses on request shaping, cost control, and the failure modes that appear in production.

### 🏗 Solutions
How complete products are built end to end — fleet routing platforms, logistics/TMS, delivery zones, store locators, territory management, ELD platforms, EV charging, and more. Plus an Architecture group covering the patterns that decide whether a system scales: routing vs matrix, caching geocoding, high-volume pipelines, multi-tenant isolation, and cost optimization.

### 💻 Examples
Production-ready code for complete workflows rather than isolated API calls — geocoding, truck routes, distance matrices, isochrones, batch pipelines, store locators, and fleet dashboards. Verified endpoints, no toy code.

### ⚖ Compare
Technical decision guides for teams evaluating HERE against Google Maps, Mapbox, TomTom, Azure Maps, and self-hosted OpenStreetMap. Aimed at engineering decisions, not marketing.

### 💬 FAQ
Direct answers to the questions engineers actually ask before choosing HERE — getting started, pricing, technical design, migration, fleet and logistics, and licensing. Phrased the way developers ask search engines and AI assistants.

---

## Principles

### Practical
Written for engineers. Implementation guidance over concepts, opinionated where experience supports it.

### Complementary to HERE
We explain the *why*, *when*, architecture, and trade-offs — and link to the official HERE documentation for endpoint and parameter detail. The two are meant to be read together.

### Honest
We recommend other platforms when they genuinely fit better — Google for consumer place search, Mapbox for advanced map styling, OpenStreetMap when owning the infrastructure is acceptable. Useful beats promotional.

---

## Writing style

Concise, technical, practical, architecture-focused, and opinionated where experience backs it. No buzzwords, no marketing copy, no generic filler.

---

## Internal linking

Every page links to related guides, use cases, architecture notes, examples, comparisons, and FAQ entries. The hub is meant to read as a connected knowledge graph, not a set of isolated articles.

---

## Goal

To be the best public implementation resource for HERE Location Services. Not the biggest or the most verbose — the most useful. If an experienced architect finishes a page having learned something they didn't know, the page did its job.