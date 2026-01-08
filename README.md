# Greenway Health EHR Clone

A fully functional mock UI clone of Greenway Health's Electronic Health Records (EHR) system. Built with Next.js 16 and Tailwind CSS for demonstration and automation testing purposes.

## Purpose

This is a **demo/mockup application** designed for:
- Showcasing UI automation workflows
- Testing automation tools against realistic healthcare software interfaces
- Training and demonstration purposes
- Developing automation scripts without access to production systems

**Note:** This is NOT affiliated with Greenway Health. This is a mock UI for testing and demonstration only. All patient data shown is fake/generated.

## Features

### Dashboard
- Today's appointments overview
- Pending tasks queue
- **Notes Pending Sign-off** - Queue for clinical notes awaiting doctor signature
- Clinical alerts (drug interactions, overdue labs)
- Recent patients sidebar

### Patient Management
- Patient registry with search and filters
- Detailed patient charts with:
  - Demographics & contact info
  - Vitals history
  - Medications list
  - Lab results
  - **Clinical Notes** with Word integration buttons
  - Orders management

### Schedule
- Daily/weekly appointment views
- Appointment status tracking (Confirmed, Checked In, In Room)
- New appointment creation modal

### Key Workflow Elements

The UI includes specific elements for clinical note workflows:

| Button | Description |
|--------|-------------|
| **Open in Word** | Simulates launching MS Word for note editing |
| **Edit in Word** | Opens specific note in Word editor |
| **Upload to EMR** | Uploads note from Word back to EMR |
| **Sign Note** | Doctor sign-off action for pending notes |

## Getting Started

### Prerequisites
- Node.js 18+
- npm or bun

### Installation

```bash
# Clone the repository
git clone https://github.com/mediar-ai/greenway-clone.git
cd greenway-clone

# Install dependencies
npm install
# or
bun install

# Start development server
npm run dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

### Build for Production

```bash
npm run build
npm run start
```

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **Language:** TypeScript

## Project Structure

```
src/
├── app/
│   ├── page.tsx          # Dashboard
│   ├── layout.tsx        # Root layout with sidebar/header
│   ├── schedule/         # Appointment scheduling
│   ├── patients/         # Patient registry & charts
│   │   ├── [id]/         # Individual patient chart
│   │   └── new/          # New patient form
│   └── lab/              # Lab results
├── components/
│   ├── Sidebar.tsx       # Main navigation
│   ├── Header.tsx        # Top header with search
│   ├── DataTable.tsx     # Reusable table component
│   ├── PatientCard.tsx   # Patient info card
│   ├── StatsCard.tsx     # Dashboard stat cards
│   ├── TabPanel.tsx      # Tabbed content panels
│   └── AppointmentModal.tsx
```

## Screenshots

The UI mimics the Greenway Health EHR interface with:
- Dark sidebar navigation
- Green accent colors
- Professional healthcare software aesthetics
- Realistic data tables and forms

## Use Cases

1. **Automation Testing:** Test UI automation tools (Selenium, Playwright, etc.) against realistic EHR interfaces
2. **Demo Workflows:** Showcase automation capabilities to healthcare clients
3. **Training:** Train automation developers on healthcare software patterns
4. **Development:** Build and test automation scripts without production access

## License

MIT License - Free to use for any purpose.

## Disclaimer

This is a mock/demonstration application. It is NOT connected to any real healthcare system and contains NO real patient data. All data displayed is fictional and for demonstration purposes only.

---

Built with [Next.js](https://nextjs.org) and [Tailwind CSS](https://tailwindcss.com)
