# Church Management System (Aribsalin — أريبصالين)
## Unified Master Technical Architecture & Developer Reference Manual

**System Version:** `2.3.0` (Servant Attendance & Spiritual Tracking Module, Multi-Event Smart QR Router, Developer God-Mode & Stealth Filter, Actionable Contacts, Dual-Login Engine, Global Zustand v5 Store, Multi-Tenant White-Label Config, Hierarchical Smart Areas)  
**Target Platform:** Mobile-First Responsive Single-Page Application (SPA) / PWA-Ready  
**Primary Language & Direction:** Arabic (`ar-EG`) / Right-to-Left (`dir="rtl"`)  
**Parish / Church:** Church of the Great Martyr St. Mina the Wonderworker & Pope Kyrillos VI — Aswan, Egypt  
**Master Blueprint Path:** `MD/PROJECT-DOCUMENTATION.md`  
**Database Schema Path:** `MD/Aribsalin schema.sql`  
**Last Updated:** November 2026  

---

## Table of Contents
- [1. Project Idea & Concept](#1-project-idea--concept)
  - [Executive Summary](#executive-summary)
  - [Core Business Problems Solved](#core-business-problems-solved)
- [2. Tech Stack & Tooling](#2-tech-stack--tooling)
  - [Core Frameworks, Libraries & Architectural Rationale](#core-frameworks-libraries--architectural-rationale)
  - [Build Pipeline, Workspace & Deployment Configuration](#build-pipeline-workspace--deployment-configuration)
- [3. User Roles & Workflows](#3-user-roles--workflows)
  - [Role-Based Access Control (RBAC) Matrix](#role-based-access-control-rbac-matrix)
  - [Primary Operational Workflows](#primary-operational-workflows)
    - [Workflow A: Multi-Event Smart QR Routing (Students vs. Servants)](#workflow-a-multi-event-smart-qr-routing-students-vs-servants)
    - [Workflow B: Manual Attendance Logging (Students & Servants)](#workflow-b-manual-attendance-logging-students--servants)
    - [Workflow C: Dual-Login Credential Resolution & Pending Account Guard](#workflow-c-dual-login-credential-resolution--pending-account-guard)
    - [Workflow D: Compensating Point Rollbacks & Zero-Overdraft Market Economy](#workflow-d-compensating-point-rollbacks--zero-overdraft-market-economy)
    - [Workflow E: Spiritual Tracking & Macro Event Management](#workflow-e-spiritual-tracking--macro-event-management)
    - [Workflow F: Hierarchical Residential Areas & Structured Address Stitching](#workflow-f-hierarchical-residential-areas--structured-address-stitching)
    - [Workflow G: Batch PDF Digital Badge Synthesis](#workflow-g-batch-pdf-digital-badge-synthesis)
- [4. Architecture & State Management](#4-architecture--state-management)
  - [End-to-End Data Flow](#end-to-end-data-flow)
  - [Global Zustand Store & Three-Phase In-Memory Data Stitching](#global-zustand-store--three-phase-in-memory-data-stitching)
  - [Database Schema Specification (Supabase PostgreSQL)](#database-schema-specification-supabase-postgresql)
  - [Database Functions & Stored Procedures (RPC)](#database-functions--stored-procedures-rpc)
- [5. Folder Structure & Deep Dive](#5-folder-structure--deep-dive)
  - [`src/` & `MD/` Directory ASCII Tree](#src--md-directory-ascii-tree)
  - [Directory & Critical File Reference](#directory--critical-file-reference)
- [6. Developer Guide & Architectural Invariants](#6-developer-guide--architectural-invariants)
  - [The Coptic Heritage Palette Design System](#the-coptic-heritage-palette-design-system)
  - [Non-Negotiable Architectural Invariants](#non-negotiable-architectural-invariants)
    - [1. Smart ID Prefixing & Gap-Filling Algorithm](#1-smart-id-prefixing--gap-filling-algorithm)
    - [2. iOS Safari Camera Freeze Prevention & Isolated File Scanner](#2-ios-safari-camera-freeze-prevention--isolated-file-scanner)
    - [3. Actionable Contact Protocol (`tel:` & `wa.me`)](#3-actionable-contact-protocol-tel--wame)
    - [4. Developer Stealth Mode & Universal God-Mode Bypass](#4-developer-stealth-mode--universal-god-mode-bypass)
    - [5. Strict Class-Only Points Economy Invariant](#5-strict-class-only-points-economy-invariant)
    - [6. Static ES Module Asset Import Requirement](#6-static-es-module-asset-import-requirement)
    - [7. PostgREST Query Chunking (`CHUNK_SIZE = 200`)](#7-postgrest-query-chunking-chunk_size--200)
    - [8. Multi-Tenant White-Label Configuration (`tenant.ts`)](#8-multi-tenant-white-label-configuration-tenantts)
    - [9. Arabic Text Search Normalization (`normalizeArabicText`)](#9-arabic-text-search-normalization-normalizearabictext)
- [7. Troubleshooting Guide](#7-troubleshooting-guide)
- [8. System Changelog](#8-system-changelog)

---

## 1. Project Idea & Concept

### Executive Summary
**Aribsalin (أريبصالين)** is an enterprise-grade, mobile-first Church Management System (ChMS) architected specifically for the liturgical, pastoral, and administrative workflows of Coptic Orthodox parishes. Engineered as a high-throughput reactive single-page application (SPA), Aribsalin unifies the management of Sunday school classes, seasonal spiritual festivals, liturgical and sacramental participation, servant preparation meetings, reward token economies, and ministry treasury accounting across every educational cohort—from Baby Class & Kindergarten (`kg`) through University & Graduates (`university_graduate`).

The platform serves five distinct operational personas—**Students (`student`)**, **Class Servants (`normal`)**, **Class Supervisors (`supervisor`)**, **General Service Leaders (`admin`)**, and **System Maintainers (`developer`)**—through a cohesive Arabic RTL interface. Core capabilities include hardware-accelerated multi-mode QR badge scanning, polymorphic student/servant check-in routing, client-side high-DPI Smart ID card rendering (`350×550px`), double-entry points ledgers with compensating rollbacks, cohort-scoped analytics, and full multi-tenant parish white-labeling isolated inside `src/config/tenant.ts`.

---

### Core Business Problems Solved

```
┌──────────────────────────────────┬─────────────────────────────────────────────────────────┐
│ CHURCH OPERATIONAL BOTTLENECK    │ ARIBSALIN ARCHITECTURAL SOLUTION                        │
├──────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ 1. Morning Check-in Bottlenecks  │ Sub-300ms O(1)/O(N) in-memory QR lookup + multi-event   │
│                                  │ batch logging from live camera or gallery uploads.      │
│ 2. Duplicate Attendance Fraud    │ Per-date, per-meeting-type deduplication sets backed by │
│                                  │ composite database constraints and scan-lock refs.      │
│ 3. Physical Badge Loss & Cost    │ Polymorphic SVG/Canvas 350x550px Smart IDs with Level-H │
│                                  │ QR error correction (30% recovery) & batch PDF export.  │
│ 4. Arbitrary Reward Inflation    │ Strict class-only +10 pt awards, append-only audit      │
│                                  │ ledger (points_transactions), & zero-overdraft guards.  │
│ 5. Servant Accountability Gap    │ Dedicated servant_attendance_logs tracking class,       │
│                                  │ service_meeting, liturgy, communion, and confession.    │
│ 6. Forgotten Login IDs           │ Dual-Login Engine resolving either Smart ID (e.g. A01,  │
│                                  │ SP101) or 11-digit Egyptian mobile (01XXXXXXXXX).       │
│ 7. Cross-Cohort Data Noise       │ Strict stage-key resolution (resolveStageKey) scoping   │
│                                  │ supervisor analytics & rosters to their assigned flock. │
│ 8. Pastoral Contact Friction     │ 1-tap native dialer (tel:) and WhatsApp (wa.me/2...)    │
│                                  │ links for personal, father, and mother mobile numbers.  │
│ 9. Unstructured Address Decay    │ Database-driven hierarchical areas, neighborhoods, and  │
│                                  │ pipe-delimited SmartAddressInput serialization.         │
│ 10. Ministry Treasury Opacity    │ Stage-attributed revenue/expense ledger with real-time  │
│                                  │ balance computation and Recharts visual breakdowns.     │
└──────────────────────────────────┴─────────────────────────────────────────────────────────┘
```

1. **Eliminating Arrival Bottlenecks:** Hundreds of students and servants arriving simultaneously after Divine Liturgy previously caused severe paper-roster congestion. `QRScanner.tsx` resolves participants against pre-hydrated Zustand memory in milliseconds, supporting simultaneous multi-event tagging (e.g., logging `liturgy`, `communion`, and `class` in a single scan) without restarting the camera stream.
2. **Preventing Duplicate Attendance & Points Fraud:** Every check-in verifies existing daily records per `meeting_type` before inserting. Furthermore, the system enforces a strict business rule: **only `class` attendance awards `+10` bonus points to students**, preventing point farming via sacramental or auxiliary event logs, and automatically revokes those `10` points if the class session is later deleted.
3. **Deterministic Smart ID Generation:** Replaces chaotic manual numbering with deterministic cohort-prefixed Smart IDs (e.g., `K001`, `P104`, `Y201`, `SP101`, `A01`) backed by a **Gap-Filling Algorithm** that reclaims deleted ID slots rather than blindly incrementing counters.
4. **Zero-Cost Digital Identity Cards:** `IDCard.tsx` and `BulkIDDownloadModal.tsx` rasterize print-ready `350×550px` Coptic-branded badges directly in the client browser at `scale: 2` (`700×1100px` effective resolution), eliminating third-party printing software.
5. **Holistic Spiritual Pastoral Care (المتابعة الروحية):** Beyond classroom attendance, both student (`StudentProfile.tsx`) and servant (`ServantProfile.tsx`) profiles track liturgical and sacramental milestones (`class`, `service_meeting`, `liturgy`, `communion`, `confession`) with chronological drill-down modals.

---

## 2. Tech Stack & Tooling

### Core Frameworks, Libraries & Architectural Rationale

| Technology | Package & Version | Architectural Role & Implementation Rationale |
|---|---|---|
| **React 18** | `react@18.3.1` / `react-dom@18.3.1` | Component rendering engine utilizing `Suspense`, `React.lazy()` route-level code splitting across all 16 route views, and `startTransition` for non-blocking profile navigation. |
| **React Router v7** | `react-router@7.13.0` / `react-router-dom@^7.18.3` | Declarative SPA routing (`BrowserRouter`), query-string mode switching (`/scanner?mode=market`, `/signup?edit=...`, `/registration?edit=...`), dynamic profile parameters (`/profile/:id`, `/servant-profile/:id`), and declarative RBAC wrappers (`RoleGuard`, `AuthGuard`). |
| **Zustand v5** | `zustand@^5.0.15` | **External reactive global state store (`useFestivalStore.ts`).**<br>*Why Zustand over React Context:* There is intentionally **no `src/contexts/` directory** in the architecture. Standard React Context broadcasts state mutations to every subscribed consumer down the tree, causing expensive React reconciliation cycles. During active 10–60 FPS hardware video scanning in `QRScanner.tsx`, Context-triggered re-renders starve the main thread, drop video frames, and destabilize mobile WebKit `MediaStream` tracks. Zustand lives outside React's component tree, allowing atomic state reads/writes and optimistic updates while keeping the live camera feed locked at smooth 60 FPS UI responsiveness. |
| **Vite 6** | `vite@6.3.5` / `@vitejs/plugin-react@4.7.0` | ESBuild/Rollup build pipeline providing instant HMR, automatic route chunking, custom `figma:asset/` virtual module resolution, and `@` → `./src` path aliasing. |
| **Tailwind CSS v4** | `tailwindcss@4.1.12` / `@tailwindcss/vite@4.1.12` | Zero-runtime CSS utility engine powered by CSS-first `@theme inline` design token mapping (`src/styles/theme.css`) and native RTL layout utilities. |
| **Supabase JS v2** | `@supabase/supabase-js@^2.106.2` | Unified BaaS client (`src/lib/supabase.ts`) managing PostgreSQL PostgREST queries, GoTrue email/password session persistence, `SECURITY DEFINER` RPC execution (`delete_servant_completely`), and public `profiles` Storage bucket uploads (`src/lib/uploadHelper.ts`). |
| **html5-qrcode** | `html5-qrcode@^2.3.8` | Hardware camera barcode engine driving rear-camera `facingMode: "environment"` streams, torch/flashlight track constraints, and a secondary isolated DOM instance (`#file-qr-reader`) for crash-free static image decoding. |
| **qrcode.react** | `qrcode.react@^4.2.0` | Vector `<QRCodeSVG />` generator configured with `level="H"` (30% Reed-Solomon error correction) so printed or phone-screen badges scan reliably despite glare, scratches, or compression. |
| **html2canvas + jsPDF** | `html2canvas@^1.4.1` / `jspdf@^4.2.1` | Client-side DOM-to-Canvas rasterizer (`scale: 2`, `useCORS: true`, `foreignObjectRendering: false`) paired with `jsPDF` (`[350, 550]` px portrait pages) to export individual PNG badges or multi-class PDF decks in memory-throttled batches of 8 cards. |
| **Recharts** | `recharts@^2.15.2` | Responsive SVG data visualization (`PieChart`, `BarChart`, `LineChart`) powering gender ratios, cohort distributions, attendance curves, points histograms, and stage-level treasury comparisons. |
| **Radix UI + Sonner + Lucide** | `@radix-ui/*`, `sonner@2.0.3`, `lucide-react@0.487.0` | Accessible headless UI primitives (`src/components/ui/`), RTL-configured toast feedback (`Tajawal, Cairo`), and crisp vector iconography. |

---

### Build Pipeline, Workspace & Deployment Configuration

- **[vite.config.ts](file:///D:/Aribsalin/Aribsalin/vite.config.ts):**
  - Registers three plugins in order: custom `figmaAssetResolver()` (maps `figma:asset/<filename>` imports to `src/assets/<filename>`), `react()`, and `tailwindcss()`.
  - Configures `@` alias to `./src`.
  - Restricts `assetsInclude` strictly to `['**/*.svg', '**/*.csv']` (never `.css`, `.ts`, or `.tsx`).
- **[pnpm-workspace.yaml](file:///D:/Aribsalin/Aribsalin/pnpm-workspace.yaml):**
  - Scopes workspace root (`packages: ['.']`) and sets `allowBuilds` guards (`@tailwindcss/oxide: false`, `core-js: false`, `esbuild: false`) for deterministic cross-platform installs on Windows and CI environments.
- **[vercel.json](file:///D:/Aribsalin/Aribsalin/vercel.json):**
  - Uses `@vercel/static-build` against `package.json`, emitting production assets into `dist/` (`vite build`).
- **Environment Variables (`.env`):**
  - `VITE_SUPABASE_URL`: Target Supabase project endpoint.
  - `VITE_SUPABASE_ANON_KEY`: Public anon JWT key consumed by `src/lib/supabase.ts` (with safe empty-string fallback to prevent white-screen crashes if `.env` is missing during local setup).

---

## 3. User Roles & Workflows

### Role-Based Access Control (RBAC) Matrix

Access control is enforced at three layers: **Route Level** (`App.tsx` + `RoleGuard.tsx`), **Action/UI Level** (conditional controls inside `Dashboard.tsx`, `ParticipantsPage.tsx`, `QRScanner.tsx`, `SessionsManagementPage.tsx`), and **Session Status Level** (`status === 'pending'` rejection).

| Route / System Capability | Student (`student`) | Servant (`normal`) | Supervisor (`supervisor`) | Admin (`admin`) | Developer (`developer`) |
|---|:---:|:---:|:---:|:---:|:---:|
| **Login Mechanism** | Smart ID or QR (`/student-portal`) | Smart ID or 11-Digit Mobile | Smart ID or 11-Digit Mobile | Smart ID or 11-Digit Mobile | Smart ID or 11-Digit Mobile |
| **Student Dossier (`/profile/:id`)** | View Self + Download Badge | View + Download Badge | View + Delete Logs | View + Delete Logs | View + Delete Logs |
| **Operational Hub (`/dashboard`)** | Denied | Core Actions | Core + Stage Mgmt | Full Admin Suite | Full Admin Suite |
| **QR Scanner (`/scanner`)** | `viewDetails` Mode Only | `class`/`liturgy`/`communion`/`confession` + Market/Points | All Events (incl. `service_meeting`) + Market/Points | All Events + Market/Points | All Events + Market/Points |
| **Participants Roster (`/participants`)** | Denied | View + Manual Attendance & Points | View + Add/Edit/Delete + Manual Ops | View + Add/Edit/Delete + Manual Ops | View + Add/Edit/Delete + Manual Ops |
| **Participant Onboarding (`/registration`)** | Denied | Denied | Create & Edit | Create & Edit | Create & Edit |
| **Analytics (`/statistics`)** | Denied | Denied | **Scoped to Own `class_stage`** | Global (All Stages) | Global (All Stages) |
| **Batch Badge PDF Export (`BulkIDDownloadModal`)** | Denied | Denied | Denied | Authorized | Authorized |
| **Servant Approval Queue (`/requests`)** | Denied | Denied | Denied | Approve / Hard-Reject | Approve / Hard-Reject |
| **Macro Event Manager (`/sessions`)** | Denied | Denied | Denied | Bulk/Single Wipe (`class`, `liturgy`, `service_meeting`) | Bulk/Single Wipe (All Tabs) |
| **Treasury & Finance (`/finance`)** | Denied | Denied | Denied | Full CRUD + Charts | Full CRUD + Charts |
| **Servant Directory (`/teachers`)** | Denied | Denied | Denied | Full CRUD + Manual Servant Attendance | Full CRUD + Manual Servant Attendance |
| **Servant Profile (`/servant-profile/:id`)** | Denied | View + Download Badge | View + Delete Servant Logs | View + Delete Servant Logs | View + Delete Servant Logs |
| **Areas Config (`/areas-management`)** | Denied | Denied | Denied | Full CRUD | Full CRUD |
| **Visibility in `/teachers` Roster** | N/A | Visible | Visible (Crown Badge) | Visible (Supervisors Group) | **Hidden (Stealth Mode)** |
| **`RoleGuard` Universal Override** | No | No | No | No | **Yes (God Mode)** |

---

### Primary Operational Workflows

#### Workflow A: Multi-Event Smart QR Routing (Students vs. Servants)
Implemented in [`src/components/shared/QRScanner.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/shared/QRScanner.tsx):

```mermaid
flowchart TD
    Scan(["Camera or #file-qr-reader Decodes QR"]) --> LockCheck{"scanLockRef Active?"}
    LockCheck -- Yes --> Ignore(["Ignore Frame"])
    LockCheck -- No --> LookupStudent["Search Zustand store.participants (id / participant_id)"]

    LookupStudent -- "Found (Student)" --> ModeBranch{"Scanner Mode?"}
    ModeBranch -- "market / addPoints" --> OpenModal["Stop Camera & Open MarketModal / AddPointsModal"]
    ModeBranch -- "viewDetails" --> NavStudent["Stop Camera & Navigate to /profile/:id"]
    ModeBranch -- "attendance" --> FilterStudentTypes["Filter out 'service_meeting' from selectedMeetingTypes"]
    FilterStudentTypes --> HasValidType{"Any Valid Student Event?"}
    HasValidType -- No --> WarnServantOnly["Toast: اجتماع خدمة مخصص للخدام فقط"]
    HasValidType -- Yes --> CheckStudentLogs["Query attendance_logs for (participant_id, today)"]
    CheckStudentLogs --> LoopStudent["Insert Missing Event Types into attendance_logs"]
    LoopStudent --> IsClassNew{"Was 'class' Newly Inserted?"}
    IsClassNew -- Yes --> Award10["Update points_balance (+10), Insert points_transactions, Update Zustand"]
    IsClassNew -- No --> SummaryStudent["Show Summarized Arabic Toast (Keep Camera Running)"]
    Award10 --> SummaryStudent

    LookupStudent -- "Not Found in Participants" --> QueryServant["Query Supabase 'servants' (ilike teacher_id or eq UUID)"]
    QueryServant -- "Found (Servant)" --> ServantMode{"Scanner Mode?"}
    ServantMode -- "viewDetails" --> NavServant["Navigate to /servant-profile/:id"]
    ServantMode -- "market / addPoints" --> RejectPoints["Toast: عمليات النقاط مخصصة للمشاركين فقط"]
    ServantMode -- "attendance" --> CheckServantLogs["Query servant_attendance_logs for (servant_id, today)"]
    CheckServantLogs --> LoopServant["Insert Missing Event Types into servant_attendance_logs (No Points)"]
    LoopServant --> SummaryServant["Toast: تم تسجيل حضور الخادم ..."]

    QueryServant -- "Not Found" --> InvalidCode["Toast: هذا الكود غير مسجل في النظام (Unlock after 1.5s)"]
```

1. **Multi-Event Pill Bar:** In `attendance` mode, `QRScanner` renders interactive toggle chips (`class`, `liturgy`, `communion`, `confession`, and `service_meeting` for `admin`/`supervisor`/`developer`), backed by `selectedMeetingTypesRef` so live camera callbacks always read the freshest selection without re-initializing `Html5Qrcode`. At least one event type must remain selected.
2. **Tier 1 — In-Memory Student Resolution:** Matches the scanned code case-insensitively against `participants` in Zustand (`id`, `participant_id`, `dbId`).
   - Filters out `service_meeting` (servants-only). If no valid student event remains, aborts with an informational toast.
   - Queries today's `attendance_logs` for the student, skips already-logged event types, and inserts newly attended types.
   - **Conditional Bonus:** Exclusively when `type === 'class'` succeeds, increments `participants.points_balance` by `+10`, logs an `'attendance_bonus'` entry in `points_transactions`, and optimistically updates Zustand (`points`, `attended: true`, `attendanceDays`).
3. **Tier 2 — Supabase Servant Fallback:** If no participant matches, queries `public.servants` via `.ilike('teacher_id', rawScanned)` with a UUID fallback `.eq('id', rawScanned)`.
   - In `attendance` mode, deduplicates against `servant_attendance_logs` for today across all `selectedMeetingTypes` (including `service_meeting`) and inserts new rows with `scanned_by: currentServant.id`.
   - In `viewDetails` mode, routes directly to `/servant-profile/${servantData.id}`.
   - In `market` or `addPoints` modes, blocks execution (`"عمليات النقاط مخصصة للمشاركين فقط"`).
4. **Scan Throttling:** Uses `scanLockRef` (2000ms cooldown on valid attendance scans, 1500ms on invalid codes) and `lastScannedCodeRef` (5000ms same-badge debounce) so the camera stays continuously active for rapid queue scanning.

---

#### Workflow B: Manual Attendance Logging (Students & Servants)
- **Students ([`ParticipantsPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/ParticipantsPage.tsx)):** Clicking the `CalendarCheck` button on any participant row opens the Manual Attendance Modal with a past/present date picker (`max={today}`) and multi-select event pills (`class (+10 نقاط)`, `liturgy`, `communion`, `confession`). Deduplicates against `attendance_logs` for the chosen date and awards `+10` points only if `class` is newly recorded.
- **Servants ([`TeachersPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/TeachersPage.tsx)):** Administrators (`admin` / `developer`) expand a stage accordion and click `CalendarCheck` next to any servant to log retroactive or same-day attendance across `class`, `service_meeting`, `liturgy`, `communion`, and `confession` into `servant_attendance_logs`.

---

#### Workflow C: Dual-Login Credential Resolution & Pending Account Guard
Implemented across [`LoginPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/LoginPage.tsx), [`SignupPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/SignupPage.tsx), [`RegistrationRequestsPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/RegistrationRequestsPage.tsx), and [`RoleGuard.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/auth/RoleGuard.tsx):
1. **Onboarding (`SignupPage.tsx`):** New servants register with personal, academic, address, and serving cohort details. The system validates 11-digit mobile uniqueness, computes a role/stage-prefixed `teacher_id` via the Gap-Filling Algorithm, creates a Supabase Auth user with synthetic email `${teacherId.toLowerCase()}@${tenantConfig.emailDomain}`, inserts the `public.servants` row with `status: 'pending'`, immediately signs out the temporary session, and displays the generated `teacher_id` for 15 seconds.
2. **Dual-Login Resolution (`LoginPage.tsx`):**
   - Strips spaces/hyphens from user input and tests `/^01[0-9]{9}$/`.
   - If the input is an 11-digit Egyptian mobile number, queries `servants.select('teacher_id').eq('mobile_personal', cleanPhone)` to resolve the underlying `teacher_id`.
   - Synthesizes `${finalTeacherId.toLowerCase()}@${tenantConfig.emailDomain}` and authenticates via `supabase.auth.signInWithPassword()`.
3. **Triple-Layer Pending Guard:** Even with valid Auth credentials, if `servantData.status === 'pending'`, `LoginPage.tsx`, `useFestivalStore.initializeAuth()`, and `RoleGuard.tsx` immediately invoke `supabase.auth.signOut()` and block access until an admin approves the request in `/requests` (`RegistrationRequestsPage.tsx`)—or hard-deletes it via `delete_servant_completely`.

---

#### Workflow D: Compensating Point Rollbacks & Zero-Overdraft Market Economy
Implemented in [`QRScanner.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/shared/QRScanner.tsx), [`MarketModal.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/modals/MarketModal.tsx), [`ManualPointsModal.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/modals/ManualPointsModal.tsx), [`StudentProfile.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/StudentProfile.tsx), and [`SessionsManagementPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/SessionsManagementPage.tsx):
1. **Zero-Overdraft Protection:** Both `MarketModal` and `ManualPointsModal` enforce integer-only positive inputs (blocking `-`, `+`, `.`, `e`) and disable submission when `pointsToDeduct > currentPoints`. Database updates clamp balances strictly via:
   $$\text{NewBalance} = \max(0, \text{CurrentBalance} - \text{DeductAmount})$$
2. **Double-Entry Audit Trail:** Every point mutation writes an immutable audit row to `points_transactions` (`'attendance_bonus'`, `'addition'`, `'market_deduct'`, `'manual_add'`, `'manual'`, or `'deduction'`) linked to `servant_id`.
3. **Compensating Attendance Rollbacks:** Deleting a student attendance entry (either individually in `StudentProfile.tsx` or via single/bulk wipe in `SessionsManagementPage.tsx`) inspects `meeting_type`:
   - If `meeting_type === 'class'`, the system fetches the fresh `points_balance`, deducts `10` points (clamped at `0`), and records a compensating `'deduction'` transaction (`"إلغاء مكافأة حضور حصة ..."`).
   - If `meeting_type` is `liturgy`, `communion`, or `confession` (or if the attendee is a servant), the log is deleted cleanly with **zero impact** on point balances.

---

#### Workflow E: Spiritual Tracking & Macro Event Management
- **Individual Spiritual Dossiers (`StudentProfile.tsx` & `ServantProfile.tsx`):** Render interactive cards under **"المتابعة الروحية"** counting logged sessions per category (`الحصص`, `اجتماعات الخدمة` for servants, `القداسات`, `التناول`, `الاعتراف`). Clicking any card opens a modal listing exact dates and scan timestamps (`ar-EG`), with per-row delete buttons restricted to `admin`, `supervisor`, and `developer`.
- **Macro Event Administration (`SessionsManagementPage.tsx`):** Provides top-level tabs for **الحصص (`class`)**, **القداسات (`liturgy`)**, and **اجتماعات الخدمة (`service_meeting`)**:
  - `class` tab groups hierarchically by **Stage → Date → {Servants, Students}**.
  - `liturgy` tab groups by **Date → {Servants, Student Stages}**.
  - `service_meeting` tab groups by **Date → Stages → Servants**.
  - Supports both single-attendee cancellation and entire-date/cohort bulk wipes using 200-ID chunked `.in()` deletes and automatic class-point rollbacks.

---

#### Workflow F: Hierarchical Residential Areas & Structured Address Stitching
Implemented in [`AreasManagementPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/AreasManagementPage.tsx) and [`SmartAddressInput.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/shared/SmartAddressInput.tsx):
1. Admins configure parish residential zones in `/areas-management` (`public.areas`), toggling `has_neighborhoods` (with a dynamic JSONB string array of neighborhoods) and `ask_building_details` (whether to prompt for building & apartment numbers).
2. `SmartAddressInput` consumes `public.areas` inside both student (`RegistrationForm.tsx`) and servant (`SignupPage.tsx`) forms, supporting custom `"أخرى (إدخال يدوي)"` fallbacks at both the area and neighborhood levels.
3. Internal fields are deterministically stitched into `address_details`:
   ```text
   الحي: الحي الأول | عمارة: 12 | شقة: 4 | ملاحظات: بجوار الصيدلية
   ```
4. When editing legacy records whose `address_details` lack structured keys (`الحي:`, `عمارة:`, `شقة:`, `ملاحظات:`), `parseAddressDetails()` preserves 100% of the legacy text inside the `notes` field without data loss.

---

#### Workflow G: Batch PDF Digital Badge Synthesis
Implemented in [`BulkIDDownloadModal.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/modals/BulkIDDownloadModal.tsx):
1. Accessible to `admin` and `developer` from `Dashboard.tsx` ("تحميل الكروت").
2. Filters `participants` by selected canonical serving cohorts via `resolveStageKey()`.
3. Renders `<IDCard />` nodes into an off-screen `350×550px` fixed container in memory-safe slices of `BATCH_SIZE = 8`, pausing `2500ms` per batch for avatars and logos to decode, rasterizing each card via `html2canvas` (`scale: 2`, JPEG quality `0.95`), and appending pages into a single portrait `jsPDF` (`ID_Cards_<stages>.pdf`).

---

## 4. Architecture & State Management

### End-to-End Data Flow

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        REACT 18 PRESENTATION LAYER                       │
│   BrowserRouter -> AuthInitializer -> Suspense -> RoleGuard -> Pages     │
└───────────────────┬──────────────────────────────────┬───────────────────┘
                    │ Subscribes & Mutates             │ Direct Page Queries
                    ▼                                  │ (Finance, Areas,
┌────────────────────────────────────────┐             │  Teachers, Sessions,
│     ZUSTAND v5 STORE (In-Memory)       │             │  Servant Logs)
│       src/store/useFestivalStore.ts    │             │
│  • isAuthenticated / isInitialized     │             │
│  • currentServant (RBAC source)        │             │
│  • viewerRole ('servant' | 'student')  │             │
│  • participants[] (stitched w/ logs)   │             │
└───────────────────┬────────────────────┘             │
                    │                                  │
                    └────────────────┬─────────────────┘
                                     ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    SUPABASE SINGLETON & STORAGE HELPERS                  │
│             src/lib/supabase.ts   •   src/lib/uploadHelper.ts            │
└────────────────────────────────────┬─────────────────────────────────────┘
                                     │ HTTPS (PostgREST / GoTrue / Storage)
                                     ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       SUPABASE POSTGRESQL BACKEND                        │
│  • auth.users                  • public.participants                     │
│  • public.servants             • public.attendance_logs                  │
│  • public.areas                • public.servant_attendance_logs          │
│  • public.points_transactions  • public.financial_transactions           │
│  • Storage Bucket: 'profiles'  • RPC: delete_servant_completely(uuid)    │
└──────────────────────────────────────────────────────────────────────────┘
```

---

### Global Zustand Store & Three-Phase In-Memory Data Stitching
Note: There is **no `src/contexts/` folder** in this codebase; all application-wide authentication and participant state is centralized in [`src/store/useFestivalStore.ts`](file:///D:/Aribsalin/Aribsalin/src/store/useFestivalStore.ts) and hydrated on boot by [`src/components/auth/AuthInitializer.tsx`](file:///D:/Aribsalin/Aribsalin/src/components/auth/AuthInitializer.tsx).

#### Three-Phase `fetchData()` Stitching Pipeline
Rather than executing nested SQL joins that degrade or hit PostgREST row limits as attendance grows, `useFestivalStore.fetchData()` executes three deterministic steps:
1. **Step 1 — Fetch Participants:** Queries `participants.select('*').order('created_at', { ascending: false })`.
2. **Step 2 — Fetch Attendance Logs:** Independently queries `attendance_logs.select('participant_id, scanned_at, attendance_date, meeting_type').limit(50000)`. If this secondary query warns/fails, participant profiles still load gracefully.
3. **Step 3 — In-Memory Class Filtering & Mapping:** Maps each database participant row into the normalized client `Participant` object:
   - Filters `logsData` for `log.participant_id === p.id` **AND** `(log.meeting_type === 'class' || log.meeting_type == null)` so sacramental logs (`liturgy`, `communion`, `confession`) never inflate classroom attendance percentages.
   - Deduplicates ISO dates (`YYYY-MM-DD`) into `attendanceDays: string[]` and computes `attended: uniqueAttendanceDays.includes(today)`.
   - Normalizes snake_case columns (`full_name`, `educational_stage`, `academic_year`, `class_or_job`, `father_of_confession`, `mobile_personal`, `mobile_father`, `mobile_mother`, `address_area`, `address_details`, `birth_date`) into camelCase `p.data`.

---

### Database Schema Specification (Supabase PostgreSQL)
Source of truth: [`MD/Aribsalin schema.sql`](file:///D:/Aribsalin/Aribsalin/MD/Aribsalin%20schema.sql)

```sql
-- 1. PARTICIPANTS (STUDENTS)
CREATE TABLE IF NOT EXISTS public.participants (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  full_name text,
  gender text,
  educational_stage text,
  birth_date date,
  class_or_job text,
  father_of_confession text,
  mobile_personal text,
  mobile_father text,
  mobile_mother text,
  address_area text,
  address_details text,
  points_balance integer DEFAULT 0,
  created_at timestamp with time zone DEFAULT now(),
  photo_url text,
  academic_year text,
  participant_id text UNIQUE,
  CONSTRAINT participants_pkey PRIMARY KEY (id)
);

-- 2. SERVANTS (LINKED 1:1 WITH SUPABASE AUTH.USERS)
CREATE TABLE IF NOT EXISTS public.servants (
  created_at timestamp with time zone DEFAULT now(),
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  full_name text,
  gender text,
  educational_stage text,
  academic_year text,
  class_or_job text,
  birth_date date,
  father_of_confession text,
  mobile_personal text UNIQUE,
  address_area text,
  address_details text,
  photo_url text,
  role text,                       -- 'normal' | 'supervisor' | 'admin' | 'developer'
  class_stage text,                -- Serving cohort key (e.g. 'kg', 'primary_12', ...)
  teacher_id text NOT NULL UNIQUE, -- Smart ID (e.g. 'A01', 'SP101', 'NK001')
  status text DEFAULT 'approved'::text, -- 'pending' | 'approved'
  CONSTRAINT servants_pkey PRIMARY KEY (id),
  CONSTRAINT servants_auth_fkey FOREIGN KEY (id) REFERENCES auth.users(id)
);

-- 3. HIERARCHICAL RESIDENTIAL AREAS
CREATE TABLE IF NOT EXISTS public.areas (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  name character varying NOT NULL UNIQUE,
  created_at timestamp with time zone DEFAULT timezone('utc'::text, now()),
  has_neighborhoods boolean DEFAULT false,
  neighborhoods jsonb DEFAULT '[]'::jsonb,
  ask_building_details boolean DEFAULT false,
  CONSTRAINT areas_pkey PRIMARY KEY (id)
);

-- 4. STUDENT ATTENDANCE & SPIRITUAL LOGS
CREATE TABLE IF NOT EXISTS public.attendance_logs (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  participant_id uuid NOT NULL,
  scanned_at timestamp with time zone DEFAULT now(),
  servant_id uuid,
  attendance_date date DEFAULT CURRENT_DATE,
  meeting_type text DEFAULT 'class'::text CHECK (
    meeting_type = ANY (ARRAY['class'::text, 'liturgy'::text, 'communion'::text, 'confession'::text])
  ),
  CONSTRAINT attendance_logs_pkey PRIMARY KEY (id),
  CONSTRAINT attendance_logs_participant_id_fkey FOREIGN KEY (participant_id) REFERENCES public.participants(id),
  CONSTRAINT attendance_logs_servant_id_fkey FOREIGN KEY (servant_id) REFERENCES public.servants(id)
);

-- 5. SERVANT ATTENDANCE & SPIRITUAL LOGS
CREATE TABLE IF NOT EXISTS public.servant_attendance_logs (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  servant_id uuid NOT NULL,
  scanned_by uuid,
  meeting_type text NOT NULL CHECK (
    meeting_type = ANY (ARRAY['class'::text, 'service_meeting'::text, 'liturgy'::text, 'communion'::text, 'confession'::text])
  ),
  attendance_date date DEFAULT CURRENT_DATE,
  scanned_at timestamp with time zone DEFAULT now(),
  CONSTRAINT servant_attendance_logs_pkey PRIMARY KEY (id),
  CONSTRAINT servant_attendance_logs_servant_id_fkey FOREIGN KEY (servant_id) REFERENCES public.servants(id),
  CONSTRAINT servant_attendance_logs_scanned_by_fkey FOREIGN KEY (scanned_by) REFERENCES public.servants(id)
);

-- 6. DOUBLE-ENTRY POINTS AUDIT LEDGER
CREATE TABLE IF NOT EXISTS public.points_transactions (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  participant_id uuid,
  servant_id uuid,
  transaction_type text,
  points_amount integer,
  description text,
  created_at timestamp with time zone DEFAULT timezone('utc'::text, now()),
  CONSTRAINT points_transactions_pkey PRIMARY KEY (id),
  CONSTRAINT points_transactions_participant_id_fkey FOREIGN KEY (participant_id) REFERENCES public.participants(id),
  CONSTRAINT points_transactions_servant_id_fkey FOREIGN KEY (servant_id) REFERENCES public.servants(id)
);

-- 7. MINISTRY TREASURY LEDGER
CREATE TABLE IF NOT EXISTS public.financial_transactions (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  type text, -- 'revenue' | 'expense'
  title text,
  amount integer,
  transaction_date date DEFAULT CURRENT_DATE,
  education_stage text,
  person_name text,
  description text,
  created_at timestamp with time zone DEFAULT now(),
  servant_id uuid,
  CONSTRAINT financial_transactions_pkey PRIMARY KEY (id),
  CONSTRAINT financial_transactions_servant_id_fkey FOREIGN KEY (servant_id) REFERENCES public.servants(id)
);
```

---

### Database Functions & Stored Procedures (RPC)

#### `public.delete_servant_completely(target_user_id uuid)`
Invoked via `supabase.rpc('delete_servant_completely', { target_user_id })` in [`TeachersPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/TeachersPage.tsx) and [`RegistrationRequestsPage.tsx`](file:///D:/Aribsalin/Aribsalin/src/pages/RegistrationRequestsPage.tsx). Executes with `SECURITY DEFINER` privileges to safely purge a servant across both `public` tables and `auth.users` without violating foreign key constraints while preserving historical student attendance, points, and financial audit rows:

```sql
CREATE OR REPLACE FUNCTION public.delete_servant_completely(target_user_id uuid)
RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  DELETE FROM public.servant_attendance_logs WHERE servant_id = target_user_id OR scanned_by = target_user_id;
  UPDATE public.attendance_logs SET servant_id = NULL WHERE servant_id = target_user_id;
  UPDATE public.points_transactions SET servant_id = NULL WHERE servant_id = target_user_id;
  UPDATE public.financial_transactions SET servant_id = NULL WHERE servant_id = target_user_id;
  DELETE FROM public.servants WHERE id = target_user_id;
  DELETE FROM auth.users WHERE id = target_user_id;
END;
$$;
```

---

## 5. Folder Structure & Deep Dive

### `src/` & `MD/` Directory ASCII Tree

```text
Aribsalin/
├── MD/
│   ├── Aribsalin schema.sql             # Authoritative PostgreSQL DDL & RPC definitions
│   ├── PROJECT-DOCUMENTATION.md         # Master technical architecture & developer blueprint
│   ├── Prompt.md                        # Documentation maintenance prompt specification
│   └── copy project.md                  # Multi-parish Git upstream cloning & sync guide
├── src/
│   ├── app/
│   │   ├── App.tsx                      # Lazy-loaded route tree, AuthInitializer & RoleGuards
│   │   └── utils/
│   │       └── stageHelpers.ts          # Merged stageLabels dictionary from tenantConfig
│   ├── assets/
│   │   └── images/
│   │       ├── church logo.png          # Parish emblem (statically imported in tenant.ts)
│   │       └── service logo.png         # Service emblem (statically imported in tenant.ts)
│   ├── components/
│   │   ├── auth/
│   │   │   ├── AuthInitializer.tsx      # Bootstraps session, data fetch, RTL Toaster & WelcomeScreen
│   │   │   └── RoleGuard.tsx            # RBAC gatekeeper, pending-status guard & Developer God Mode
│   │   ├── forms/
│   │   │   └── RegistrationForm.tsx     # Reusable student create/edit form + photo upload + SmartAddressInput
│   │   ├── layout/
│   │   │   └── AppMain.tsx              # Legacy/auxiliary stateful layout container
│   │   ├── modals/
│   │   │   ├── AddPointsModal.tsx       # Positive integer bonus points modal (QR addPoints mode)
│   │   │   ├── BulkIDDownloadModal.tsx  # Batch 8-card off-screen html2canvas -> jsPDF exporter
│   │   │   ├── ManualPointsModal.tsx    # Add/subtract points modal with Arabic search & overdraft guard
│   │   │   └── MarketModal.tsx          # Store redemption modal with zero-overdraft validation
│   │   ├── shared/
│   │   │   ├── IDCard.tsx               # Polymorphic 350x550px Student & Servant digital badge
│   │   │   ├── ImageWithFallback.tsx    # Resilient image component with fallback state
│   │   │   ├── ParticipantsList.tsx     # Shared participant list presenter
│   │   │   ├── QRScanner.tsx            # Multi-mode camera/file QR scanner & Smart Student/Servant Router
│   │   │   ├── SmartAddressInput.tsx    # Dynamic Area -> Neighborhood -> Building/Apt -> Notes stitcher
│   │   │   ├── TestQRCode.tsx           # Development QR code test fixture
│   │   │   └── WelcomeScreen.tsx        # First-visit onboarding overlay (persisted via localStorage)
│   │   └── ui/                          # 48 Shadcn/Radix UI & Tailwind v4 atomic primitives
│   │       ├── accordion.tsx, alert-dialog.tsx, alert.tsx, aspect-ratio.tsx, avatar.tsx,
│   │       ├── badge.tsx, breadcrumb.tsx, button.tsx, calendar.tsx, card.tsx, carousel.tsx,
│   │       ├── chart.tsx, checkbox.tsx, collapsible.tsx, command.tsx, context-menu.tsx,
│   │       ├── dialog.tsx, drawer.tsx, dropdown-menu.tsx, form.tsx, hover-card.tsx,
│   │       ├── input-otp.tsx, input.tsx, label.tsx, menubar.tsx, navigation-menu.tsx,
│   │       ├── pagination.tsx, popover.tsx, progress.tsx, radio-group.tsx, resizable.tsx,
│   │       ├── scroll-area.tsx, select.tsx, separator.tsx, sheet.tsx, sidebar.tsx,
│   │       ├── skeleton.tsx, slider.tsx, sonner.tsx, switch.tsx, table.tsx, tabs.tsx,
│   │       ├── textarea.tsx, toggle-group.tsx, toggle.tsx, tooltip.tsx, use-mobile.ts, utils.ts
│   ├── config/
│   │   └── tenant.ts                    # Single-file multi-tenant parish config, stage resolver & ID prefixes
│   ├── lib/
│   │   ├── supabase.ts                  # Singleton Supabase client initialization
│   │   └── uploadHelper.ts              # Uploads avatars to 'profiles/{participants|servants}/' bucket
│   ├── pages/
│   │   ├── AreasManagementPage.tsx      # Admin CRUD for hierarchical areas & JSONB neighborhoods
│   │   ├── Dashboard.tsx                # Role-adaptive command hub & BulkIDDownloadModal launcher
│   │   ├── FinancePage.tsx              # Revenue/expense ledger, filters & Recharts analytics
│   │   ├── LoginPage.tsx                # Dual-Login (Smart ID or 01XXXXXXXXX mobile) + pending guard
│   │   ├── ParticipantsPage.tsx         # Diacritic-insensitive search, 3-way filters, manual attendance/points
│   │   ├── RegistrationPage.tsx         # Student onboarding/editing controller + Gap-Filling Smart IDs
│   │   ├── RegistrationRequestsPage.tsx # Pending servant approval & RPC hard-rejection queue
│   │   ├── RoleSelectionPage.tsx        # Landing gateway (Servants Login vs. Student Portal)
│   │   ├── ServantProfile.tsx           # Servant dossier, badge/QR export, spiritual tracking & tel:/wa.me
│   │   ├── SessionsManagementPage.tsx   # Macro Class/Liturgy/Service-Meeting inspector & chunked bulk wipe
│   │   ├── SignupPage.tsx               # Servant registration & admin edit form + Gap-Filling teacher_id
│   │   ├── StatisticsPage.tsx           # Supervisor-scoped or global Recharts demographic/attendance metrics
│   │   ├── StudentPortalLogin.tsx       # Passwordless student lookup by Smart ID or QR scan
│   │   ├── StudentProfile.tsx           # Student dossier, badge/QR export, spiritual tracking & guardian links
│   │   └── TeachersPage.tsx             # Stage-grouped servant roster, Stealth filter & manual attendance
│   ├── store/
│   │   └── useFestivalStore.ts          # Zustand v5 global reactive store & in-memory log stitcher
│   ├── styles/
│   │   ├── fonts.css                    # Arabic webfont imports (Tajawal / Cairo)
│   │   ├── globals.css                  # Global RTL & base layout rules
│   │   ├── index.css                    # Master stylesheet entry imported by main.tsx
│   │   ├── tailwind.css                 # Tailwind CSS v4 directives & tw-animate-css
│   │   └── theme.css                    # Coptic Heritage Palette tokens & @theme inline mappings
│   ├── types/
│   │   └── index.ts                     # Core TypeScript contracts (StudentData, Participant, TeacherData, Area)
│   ├── utils/
│   │   └── textUtils.ts                 # normalizeArabicText() for resilient Arabic search matching
│   ├── main.tsx                         # React DOM root mount
│   └── vite-env.d.ts                    # Vite client & ImportMetaEnv type declarations
├── package.json
├── pnpm-workspace.yaml
├── vercel.json
└── vite.config.ts
```

---

### Directory & Critical File Reference

- **`src/config/tenant.ts`:** Centralizes parish identity (`churchName`, `serviceName`, `emailDomain`), static logo imports, canonical `educationStages`, `servantEducationStages`, `educationYears`, `servingStages`, `CLASS_LABELS`, `resolveStageKey(stage, year)` (normalizes primary grades `1–2` → `primary_12`, `3–4` → `primary_34`, `5–6` → `primary_56`, and universities/graduates → `university_graduate`), and `generateSmartIdPrefix(stage, year)`.
- **`src/components/shared/IDCard.tsx`:** Polymorphic `350×550px` card (`id="id-card"`). Inspects `teacher_id` vs. `participant_id` to switch labels (`"كود الخادم"` with role/serving-stage subtitle vs. `"رقم المشارك"` with education stage/year subtitle) and encodes the resolved Smart ID inside a `130px` Level-H `<QRCodeSVG />`. Uses explicit inline hex/rgba styles alongside `#8B1538` and `#C9A961` gradients so `html2canvas` renders identically across all browsers without Tailwind `oklch()` parsing failures.
- **`src/lib/uploadHelper.ts` (`uploadProfileImage`):** Generates collision-resistant filenames (`${randomBase36}_${Date.now()}.${ext}`), uploads to the Supabase Storage `'profiles'` bucket under `participants/` or `servants/`, and returns the public CDN URL. Also revokes temporary `blob:` preview URLs on unmount in forms to prevent memory leaks.
- **`src/pages/StatisticsPage.tsx`:** Automatically detects `currentServant.role === 'supervisor'` and scopes all metrics, top-performer leaderboards, gender pie charts, and timeline curves strictly to `resolveStageKey(currentServant.class_stage)`, computing `effectiveTotalDays` exclusively from that cohort's active session dates so class attendance percentages remain mathematically accurate.

---

## 6. Developer Guide & Architectural Invariants

### The Coptic Heritage Palette Design System
Defined in [`src/styles/theme.css`](file:///D:/Aribsalin/Aribsalin/src/styles/theme.css) and mapped into Tailwind CSS v4 via `@theme inline`:

| Semantic Token | CSS Variable | Hex / Value | Liturgical & Visual Role |
|---|---|---|---|
| **Imperial Coptic Burgundy** | `--primary` | `#8B1538` | Primary headers, CTA buttons, active tabs, ID card borders & gradients |
| **Ecclesiastical Gold** | `--secondary` / `--ring` | `#C9A961` | Smart ID typography, supervisor crowns, points badges, focus rings |
| **Warm Liturgical Parchment** | `--background` | `#FAF7F2` | Page canvas reducing harsh glare on mobile screens |
| **Pure Alabaster Card** | `--card` | `#ffffff` | Elevated content cards and modal surfaces |
| **Aged Manuscript Sand** | `--muted` | `#E8DCC8` | Subtle hover states, inactive pills, and secondary containers |
| **Deep Icon Bronze** | `--foreground` | `#3D2817` | High-contrast primary Arabic body and heading typography |
| **Warm Umber** | `--muted-foreground` | `#6B5744` | Subtitles, metadata timestamps, and helper captions |
| **Burgundy Hairline** | `--border` | `rgba(139, 21, 56, 0.15)` | Card borders and section dividers |

> **Important Note for `html2canvas` Targets:** Inside `IDCard.tsx`, always keep explicit hex/rgba inline styles (`#8B1538`, `#C9A961`, `#6B5744`, `#ffffff`) rather than CSS `oklch(...)` tokens, because `html2canvas` v1.4 lacks an `oklch` color parser.

---

### Non-Negotiable Architectural Invariants

#### 1. Smart ID Prefixing & Gap-Filling Algorithm
Never generate IDs using `count + 1` or `MAX + 1` in production onboarding flows (`RegistrationPage.tsx` and `SignupPage.tsx`). Always compute the deterministic prefix via `generateSmartIdPrefix()` and assign the **lowest missing positive integer**:
- **Student Prefix Formula:** `<StageChar><YearChar>` → `K0..K2` (KG), `P1..P6` (Primary), `Y1..Y3` (Preparatory), `S1..S3` (Secondary), `G1..G7` (University), `G0` (Graduates) + 2-digit zero-padded number (e.g., `P101`, `G005`).
- **Servant Prefix Formula:**
  - `admin` → `A` + 2-digit number (e.g., `A01`).
  - `supervisor` → `S` + `<StagePrefix>` + 2-digit number (e.g., `SP101`, `SK001`).
  - `normal` → `N` + `<StagePrefix>` + 2-digit number (e.g., `NP302`, `NY001`).

```typescript
let nextNum = 1;
if (existingIds && existingIds.length > 0) {
  const numbers = existingIds
    .map(row => parseInt(String(row.participant_id).replace(prefix, ''), 10))
    .filter(n => !isNaN(n))
    .sort((a, b) => a - b);

  for (const num of numbers) {
    if (num === nextNum) nextNum++;
    else if (num > nextNum) break; // Reclaim the first deleted gap!
  }
}
const smartId = `${prefix}${String(nextNum).padStart(2, '0')}`;
```

#### 2. iOS Safari Camera Freeze Prevention & Isolated File Scanner
1. **Zero Vibration Rule:** **NEVER** call `navigator.vibrate()` anywhere in `QRScanner.tsx` or scan callbacks. Calling the Vibration API on iOS Safari freezes or crashes active `MediaStreamTrack` camera feeds.
2. **Dual-DOM Scanner Isolation:** Live camera streaming uses `#qr-reader` (`scannerRef`), whereas gallery image uploads **must** instantiate a separate `new Html5Qrcode('file-qr-reader')` targeting the hidden `<div id="file-qr-reader" className="hidden" />`. If direct file scanning fails, fallback to the built-in Canvas Normalizer (`ctx.imageSmoothingEnabled = false` on a solid `#ffffff` canvas bounded between `300px` and `1200px`) before throwing an error.
3. **Non-Blocking Back Navigation (`handleSafeBack`):** Always guard `scannerRef.current.stop()` with a `500ms` fallback timeout so UI navigation never deadlocks if a mobile browser's media track hangs during teardown.

#### 3. Actionable Contact Protocol (`tel:` & `wa.me`)
Every phone number rendered in profile views (`StudentProfile.tsx` for personal, father, and mother mobiles; `ServantProfile.tsx` for servant mobile) **must** render both:
- **Native Dialer Anchor:** `<a href="tel:${mobile}" dir="ltr">${mobile}</a>`
- **Direct WhatsApp Anchor:** `<a href="https://wa.me/2${mobile}" target="_blank" rel="noopener noreferrer">` (prepending Egypt's country code `2` to the 11-digit `01XXXXXXXXX` local number to form `201XXXXXXXXX`), accompanied by the inline SVG WhatsApp icon.

#### 4. Developer Stealth Mode & Universal God-Mode Bypass
- **God-Mode RBAC Override (`RoleGuard.tsx`):**
  ```typescript
  const userRole = currentServant.role || 'normal';
  if (userRole !== 'developer' && !allowedRoles.includes(userRole)) {
    return <Navigate to="/dashboard" replace />;
  }
  ```
  Additionally, component-level privilege checks (`isAdmin`, `canManage`, `canDeleteAttendance`, `canSelectMeetingType`) must always include `'developer'` alongside `'admin'`.
- **Stealth Mode Directory Filter (`TeachersPage.tsx`):**
  ```typescript
  const { data, error } = await supabase
    .from('servants')
    .select('*')
    .eq('status', 'approved')
    .neq('role', 'developer');
  ```
  Accounts with `role = 'developer'` must never appear in church servant directories or headcount totals, nor should `'developer'` be selectable in the public `SignupPage.tsx` role dropdown.

#### 5. Strict Class-Only Points Economy Invariant
- Student attendance logs support `'class'`, `'liturgy'`, `'communion'`, and `'confession'`.
- **Award Rule:** Only `'class'` awards `+10` points, writes an `'attendance_bonus'`/`'addition'` row to `points_transactions`, and counts toward classroom `attendanceDays` / `attended` status in `useFestivalStore`.
- **Rollback Rule:** Deleting an `attendance_logs` row must deduct `10` points (`Math.max(0, balance - 10)`) **if and only if** `meeting_type === 'class'`. Deleting `'liturgy'`, `'communion'`, `'confession'`, or any `servant_attendance_logs` record must never alter participant point balances.

#### 6. Static ES Module Asset Import Requirement
Bundled logos and images must be imported statically at the top of `src/config/tenant.ts` (or component modules) so Vite hashes and inlines/bundles them accurately for production builds and `html2canvas` capture:
```typescript
// REQUIRED
import churchLogo from '../assets/images/church logo.png';

// FORBIDDEN (breaks in Vite production builds & blank IDCard exports)
const churchLogo = new URL('../assets/images/church logo.png', import.meta.url).href;
```

#### 7. PostgREST Query Chunking (`CHUNK_SIZE = 200`)
Whenever deleting or updating large ID arrays via `.in('id', ids)` (such as macro event wipes in `SessionsManagementPage.tsx`), slice the array into chunks of `200` UUIDs per request to prevent HTTP `414 URI Too Long` failures on Supabase PostgREST endpoints.

#### 8. Multi-Tenant White-Label Configuration (`tenant.ts`)
Never hardcode church names, synthetic email domains, stage dictionaries, or logo paths inside UI components. Always consume `tenantConfig`, `resolveStageKey()`, and `generateSmartIdPrefix()` from `src/config/tenant.ts` so downstream sister parishes can pull upstream updates cleanly without merge conflicts outside `tenant.ts`.

#### 9. Arabic Text Search Normalization (`normalizeArabicText`)
All user-facing name/ID search filters (`ParticipantsPage.tsx`, `ManualPointsModal.tsx`) must pass both the search query and target strings through `normalizeArabicText()` (`src/utils/textUtils.ts`) so variations in Arabic hamzas (`أ / إ / آ → ا`), taa marbouta (`ة → ه`), alef maksoura (`ى → ي`), and diacritics (`التشكيل`) match seamlessly.

---

## 7. Troubleshooting Guide

### 1. Logos Not Displaying on ID Cards
- **Root Cause:** Dynamic asset resolution using `new URL()` fails under Vite production bundling.
- **Resolution:** Convert all image paths to static ES module imports (`import churchLogo from '...'`).

### 2. ID Card Download Failing or Blank
- **Root Cause:** `html2canvas` cannot access remote image assets without CORS or cannot find the container.
- **Resolution:** Verify the target element has `id="id-card"`, ensure `useCORS: true` is configured in `html2canvas`, and ensure all images originate from local static imports or CORS-enabled storage buckets.

### 3. Arabic Text Rendering Backwards or Disconnected
- **Root Cause:** Missing Right-to-Left CSS context.
- **Resolution:** Ensure the parent container has `dir="rtl"` and uses an Arabic-supported font (`Tajawal`, `Cairo`, `sans-serif`).

### 4. iOS Safari Camera Freezing on Scan
- **Root Cause:** `navigator.vibrate()` call triggered on barcode detection locks the iOS hardware camera thread.
- **Resolution:** Remove all calls to `navigator.vibrate()`. Manage scan throttling strictly via React `useRef` timestamps.

### 5. Camera Permission Denied
- **Root Cause:** Modern browsers block camera access on non-secure origins.
- **Resolution:** Serve the application over `https://` or `localhost`. Plain `http://` domain hosting will block `getUserMedia()`.

### 6. Duplicate Key Constraint Error on Attendance
- **Root Cause:** Attempting to insert a duplicate record for a participant or servant on the same date.
- **Resolution:** The UI gracefully handles error code `23505` by displaying an informative toast (*"تم تسجيل الحضور اليوم مسبقاً"*), preventing application crashes.

---

## 8. System Changelog

### [2.3.0] - September 2026 (Current Version)
- **Added:** Servant Attendance Module (`servant_attendance_logs` table) tracking `class`, `service_meeting`, `liturgy`, `communion`, and `confession` event types.
- **Added:** Smart QR Router in `QRScanner.tsx` dynamically identifying Students vs. Servants from a single camera feed.
- **Added:** Multi-Event Selector UI toggle pills in `QRScanner.tsx`, `ParticipantsPage.tsx`, and `TeachersPage.tsx` allowing simultaneous multi-event logging (`class`, `liturgy`, `communion`, `confession`, and `service_meeting`) while restricting `+10` bonus points strictly to student `class` attendance.
- **Added:** Manual Servant Attendance feature and modal in `TeachersPage.tsx` with per-event duplicate checking.
- **Added:** Spiritual Tracking ("المتابعة الروحية") dashboards and chronological inspection/deletion modals across `StudentProfile.tsx` and `ServantProfile.tsx`, plus unified macro event management (`الحصص`, `القداسات`, `اجتماعات الخدمة`) in `SessionsManagementPage.tsx`.
- **Added:** Hierarchical Residential Areas administration (`AreasManagementPage.tsx`, `areas` table) and `SmartAddressInput.tsx` structured address stitcher/parser.
- **Added:** Developer "God Mode" (Stealth Mode invisibility on servant rosters in `TeachersPage.tsx` + Universal RBAC Bypass in `RoleGuard.tsx`).
- **Added:** Polymorphic `IDCard.tsx` component supporting both Students and Servants, paired with `BulkIDDownloadModal.tsx` for batch PDF badge exports.
- **Added:** Actionable contact links (`tel:` for phone dialers and authentic SVG brand icon for `wa.me` WhatsApp chats) across `StudentProfile.tsx` and `ServantProfile.tsx`.
- **Added:** Multi-tenant white-labeling configuration module (`src/config/tenant.ts`) and global Zustand v5 state store (`src/store/useFestivalStore.ts`).
- **Added:** Secure database RPC `delete_servant_completely` for cascading servant deletions.

### [1.6.1] - 2026-06-17
- **Fixed:** Signup session persistence and path normalization.
- **Fixed:** ID Card download stability across mobile WebKit browsers.

### [1.5.0] - 2026-06-05
- **Added:** Isolated File Scanner (`#file-qr-reader`) for processing uploaded QR badge photos.
- **Fixed:** iOS Safari camera freeze resolved by eliminating `navigator.vibrate()` calls.
- **Fixed:** Blurry QR code borders corrected via canvas normalization without smoothing.

### [1.1.0] - 2026-05-24
- **Added:** `IDCard` component with high-resolution PNG generation via `html2canvas`.
- **Fixed:** Critical logo display issue resolved by enforcing static ES imports.

### [1.0.0] - 2026-05-00
- **Initial Release:** Core platform release, Sunday school participant registration, QR check-in, points ledger, and financial management.
