# WebappIT Implementation Plan

This document outlines the approach for building the IT portal for multiple campuses, with UI/UX inspired by the clean, cute, and warm aesthetic of [Dinotaeng](https://en.dinotaeng.com/). The application will feature IT news, announcements, and a dashboard indicating ticket statuses.

## User Review Required
> [!IMPORTANT]
> Please review and provide the following information so we can proceed:
> 1. **Ticket System URL**: What is the link to your existing Ticket website? We need this so the "Tickets" button can redirect users there.
> 2. **Campuses**: Could you list the names of the different campuses you want in the top selector?
> 3. **Tech Stack**: We plan to use **React (via Vite)** and **Vanilla CSS**. Is this acceptable? (We will avoid TailwindCSS to ensure maximum design flexibility as per our web dev guidelines).

## Proposed Changes

We will build this as a Single Page Application (SPA) using React. The design will use soft beige/warm colors, rounded edges, and clean typography.

### 1. Project Setup
- Execute `npx -y create-vite@latest . --template react` to initialize the project in `c:\Users\kuson.h\Downloads\WebappIT`.
- Clean up default Vite boilerplate (Assets, App.css, etc.).

### 2. Design System & Styling
#### [NEW] `src/index.css`
Will contain all CSS variables for the Dinotaeng palette:
- Backgrounds: Warm white/light beige.
- Accents: Soft browns, faded oranges/greens.
- Typography: Clean sans-serif (e.g., Quicksand or Nunito from Google Fonts).
- Reusable classes for cards, buttons, and grid layouts.

### 3. React Components
#### [NEW] `src/components/Header.jsx`
Will include a placeholder Logo, navigation links, and a Campus Dropdown selector.

#### [NEW] `src/components/HeroBanner.jsx`
A wide, welcoming banner with a supportive IT illustration concept and a greeting text.

#### [NEW] `src/components/TicketDashboard.jsx`
A widget that displays mock numbers for "Open", "In Progress", and "Resolved" tickets, along with a prominent button linking to your external ticket system.

#### [NEW] `src/components/Announcements.jsx`
A dedicated alert bar or card highlighting urgent IT information (e.g., "Scheduled Maintenance this weekend").

#### [NEW] `src/components/NewsGrid.jsx`
A responsive grid of cards containing the latest IT news and updates with small thumbnail placeholders.

### 4. Page Assembly
#### [MODIFY] `src/App.jsx`
Import and layout all the components (`Header`, `HeroBanner`, `TicketDashboard`, `Announcements`, `NewsGrid`) into a cohesive, responsive dashboard.

## Verification Plan

### Automated Tests
- This is a brand new project, so there are no existing tests. We will verify that the React application builds correctly without syntax or resolution errors by running `npm run build`.

### Manual Verification
1. Start the local development server using `npm run dev`.
2. Open the provided `localhost` URL in the browser.
3. Verify that the "Campus" dropdown contains the options provided by the user.
4. Verify that the visual style matches the required clean and cute aesthetic.
5. Verify that clicking the "Go to Tickets" button opens the correct Ticket URL.
6. Verify responsive behavior on simulated mobile and desktop screen sizes.
