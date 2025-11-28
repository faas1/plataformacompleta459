# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** Supabase PostgreSQL, managed with Drizzle ORM. All core features (authentication, dashboard, clients, tasks, etc.) work with Replit's built-in PostgreSQL. Supabase can be configured later for form submissions sync and workspace data backup.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
- **Form System:** Multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.

## Recent Changes

### GitHub Import Setup (November 28, 2025)
Successfully imported and configured the project from GitHub to Replit:

**Completed Setup Steps:**
1. ✅ Dependencies - Installed all npm packages (988 packages)
2. ✅ PostgreSQL Database - Already provisioned with DATABASE_URL configured
3. ✅ JWT_SECRET - Auto-generated and configured as environment variable for authentication
4. ✅ Database Migrations - Successfully ran `npm run db:push` to create all database tables
5. ✅ Vite Configuration - Already properly configured with `allowedHosts: ['all']` for Replit proxy
6. ✅ Workflow Setup - Configured "Start Application" workflow running on port 5000
7. ✅ Application Running - Server successfully serving on port 5000 with Vite dev server
8. ✅ Deployment Configuration - Configured for VM deployment with build and run commands

**Current Status:**
- Application is running successfully on port 5000
- Default login credentials: admin@example.com (check server logs for password on first run)
- Database seeded with 7 default WhatsApp labels
- Background job queues initialized (emails, analytics, notifications, data-processing)
- Core features (authentication, dashboard, workspace) fully operational
- Optional services (Supabase, Redis, WhatsApp, etc.) can be configured via `/configuracoes`

**Environment Configuration:**
- `DATABASE_URL` - PostgreSQL database (configured)
- `JWT_SECRET` - JWT authentication secret (configured)
- `SESSION_SECRET` - Session authentication (auto-configured by Replit)

**Next Steps for Production:**
- Configure optional integrations via the settings page at `/configuracoes`
- Update default admin credentials for security
- Set up custom Supabase instance for form submissions (optional)
- Configure Redis for improved caching performance (optional)
- Set up WhatsApp Business via Evolution API (optional)

### WhatsApp Integration & Lead Sync Fixes (November 28, 2025)

**Critical Bug Fixes:**
1. **Phone Normalization** - Fixed the frontend `normalizePhoneForDatabase` function to properly add the 9th digit for 12-digit Brazilian phone numbers (55+DDD+8 digits → 55+DDD+9+8 digits), matching the backend logic
2. **Conversation History** - Backend routes now honor the frontend's `limit` parameter instead of hardcoding 100 messages. Default increased to 200 messages for more complete history

**Form Submission Sync:**
- Successfully synced 17 form submissions from Supabase
- 11 approved leads (green "Aprovado formulário" label)
- 2 rejected leads (red "Reprovado formulário" label)
- 3-tier label matching: exact status match → partial form_status → fallback "not_sent"

**Key Files Modified:**
- `src/features/whatsapp-platform/WhatsAppPlatformPage.tsx` - Phone normalization logic
- `server/formularios/routes.ts` - Message limit parameter support
- `server/routes/formularios-complete.ts` - Message limit parameter support
- `src/features/whatsapp-platform/lib/evolutionApi.ts` - Default limit increased to 200

### QZ Tray Printer Integration (November 28, 2025)

Implemented complete 1-click thermal label printing via QZ Tray integration:

**New Features:**
1. **QZ Tray Integration** - Direct connection to local thermal printers (Zebra, Elgin, etc.)
2. **Automatic Printer Detection** - Discovers available printers via QZ Tray WebSocket
3. **Multi-Printer Support** - Save multiple printer configurations, set default printer
4. **ZPL/EPL/ESC-POS Support** - Generates native printer commands for thermal printers
5. **Label Field Configuration** - Configurable fields (description, barcode, price, reference, etc.)
6. **Label Size Presets** - 19 pre-configured label sizes from 25x10mm to 100x50mm
7. **Dynamic DPI Support** - Supports 152, 203, 300, and 600 DPI printers with accurate mm→dots conversion using formula: `dpi / 25.4`

**Technical Implementation:**
- Database table: `printer_configs` - Stores printer settings per tenant with multi-tenant isolation
- Backend API: `/api/printer-config` - Full CRUD operations for printer configurations
- Frontend hook: `usePrinter` - Manages QZ Tray connection state, printer discovery, and printing
- QZ Tray library loaded via CDN in index.html

**Key Files:**
- `shared/db-schema.ts` - Added `printerConfigs` table definition
- `server/routes/printerConfig.ts` - Backend API routes for printer CRUD
- `src/hooks/usePrinter.ts` - React hook for printer management
- `src/features/produto/types/printer.types.ts` - TypeScript type definitions
- `src/features/produto/components/Printer/PrinterConfig.tsx` - Printer configuration UI
- `src/features/produto/components/Printer/PrintLabelDialog.tsx` - Print dialog with QZ Tray

**How to Use:**
1. Install QZ Tray on the local computer (https://qz.io/)
2. Navigate to Products > Printer Configuration
3. Click "Connect to QZ Tray" to detect available printers
4. Select a printer and configure label settings
5. Save the configuration (first saved becomes default)
6. In product list, click print icon to open print dialog
7. Click "Imprimir" to send label directly to thermal printer