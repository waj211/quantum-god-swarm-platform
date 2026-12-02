![Quantum GOD Swarm Platform](assets/banner.svg)

# Quantum GOD Swarm Platform

A web control plane for managing agent swarms: agents, algorithms, security events, version control, workflows and observability, behind role-based access. Built by William Johnson.

## Pages

Public: landing, sign-in, sign-up.
Protected: dashboard, swarm, algorithms, security, QVC (version control ledger), workflows, config, observability, admin.

## Access control

- Clerk authentication on the React frontend and Express backend
- Three roles: `god`, `operator`, `viewer` (hierarchy: god above operator above viewer)
- The first user to sign in becomes `god`; everyone after defaults to `viewer`
- `requireAuth` and `requireRole(role)` guard API routes

## Data model (Drizzle ORM, PostgreSQL)

agents, algorithms (12 quantum-inspired algorithms), security breach events, QVC commits, workflows, activity events, system config, user roles.

## Stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, Tailwind CSS, shadcn/ui, framer-motion, Recharts |
| Backend | Express 5, TypeScript, Zod |
| Data | PostgreSQL, Drizzle ORM, Orval API codegen from an OpenAPI spec |
| Auth | Clerk |
| Workspace | pnpm monorepo, Node 24, TypeScript 5.9 |

## Status

Developed in Replit. This repository holds the project overview; source is synced from the Replit workspace.

More of my work: https://github.com/waj211
