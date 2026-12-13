# Manoa Bathroom Finder

## Table of contents

* [Overview](#overview)
* [Deployment](#deployment)
* [Milestones](#milestones)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Continuous Integration](#continuous-integration)
* [Example enhancements](#example-enhancements)
* [Team](#team)

## Overview

Manoa Bathroom Finder helps the UH Mānoa community find and compare campus restrooms. Visitors can search by building, floor, or room, then check details such as accessibility, amenities, and opening and closing hours when available. They can also read community reviews and recent condition reports. The system helps students, staff, and visitors find restrooms that fit their location and needs.

The interactive campus map connects location pins to restroom listings and shows restrooms on different floors at a shared location.

Signed-in users can save favorites, rate restrooms, post quick condition updates, and propose new listings or corrections, including suggested opening and closing times. Administrators manage restroom records and review submissions before applying corrections. An admin-only Edit Restroom button on detail pages opens the existing edit form for the selected restroom.

The app uses Next.js, React, Bootstrap, Leaflet, Auth.js, Prisma, and PostgreSQL.

## Deployment

The manoa-bathroom-finder project home page is deployed at [manoa-bathroom-finder.github.io](https://manoa-bathroom-finder.github.io/).

[Open the deployed application on Vercel](https://manoa-bathroom-finder.vercel.app/).

The application source is available in the [manoa-bathroom-finder repository](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder).

- [GitHub organization](https://github.com/manoa-bathroom-finder)
- [Documentation repository](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder.github.io)

## Milestones

### Milestone 1

The [M1 Project board](https://github.com/orgs/manoa-bathroom-finder/projects/2) tracks the first release, including completed issues and their estimated and actual effort.

### Milestone 2

The [M2 Project board](https://github.com/orgs/manoa-bathroom-finder/projects/5) tracks work completed for the second release, including the searchable directory, individual restroom pages, closing times, and end-to-end tests for account and submission workflows.

### Milestone 3

The [M3 Project board](https://github.com/orgs/manoa-bathroom-finder/projects/6) tracks work on the final release, including map pins connected to restroom listings, multiple floors at shared map locations, opening and closing hours, user-submitted hours corrections, admin edit shortcuts, real-data verification, testing, and documentation.

## User Guide

The screenshots show examples from the running app. Listings, reviews, and reports can change over time.

### Landing Page

Use **All Bathrooms** to browse the directory, **Interactive Map** to open the campus map, or **Sign in** to access your dashboard.

![Manoa Bathroom Finder landing page with navigation, a sign-in button, and a campus photo](images/current-app/landing.png)

Campus photo by Travis Thurston, licensed under CC BY-SA 3.0. [Original photo](https://commons.wikimedia.org/wiki/File:UniversityHawaiiManoaCampusRoundtop.jpg) · [License](https://creativecommons.org/licenses/by-sa/3.0/)

### Accounts

Select **Sign Up** on the sign-in page to register with an email address and a password. After signing in, open the account menu to **Change Password** or **Sign Out**.

![Sign-in page with email and password fields and a sign-up link](images/current-app/sign-in.png)

![Account registration form with email, password, and password confirmation](images/current-app/sign-up.png)

![Change Password form with fields for the current password and the new password](images/current-app/change-password.png)

![Sign-out confirmation with Sign Out and Cancel buttons](images/current-app/sign-out.png)

### Bathroom Directory

Search by building, floor, room number, amenity, or notes. Use the filters to narrow results by building, floor, restroom type, amenity, minimum stall count, renovation status, accessibility, or photo availability. Sort by building, rating, stall count, or most recent renovation. Select **View all fields & details** on a result to open the listing.

![Campus bathroom directory showing the search bar, filters, and restroom cards](images/current-app/directory.png)

### Interactive Map

Pan and zoom the campus map and select a pin to see the restrooms at that location. A pin can list multiple restrooms on different floors. Select a restroom in the popup to open its detail page. Use the map's **Filters** to search by building or narrow pins by restroom type, accessibility, and amenities. The **Find a Restroom** list below the map also lets you search, filter, and open listings.

![Campus map with restroom pins, a filter panel, and an open POST Building popup listing restrooms by floor](images/current-app/map.png)

### Bathroom Details

The detail page shows the building, floor, room number, restroom type, stall count, renovation year, accessibility, and amenities when recorded. Check **Hours** for opening and closing information and follow **Check official hours** when a source is available. Select a photo to open the gallery. The page also shows overall, cleanliness, and odor scores from approved reviews alongside recent condition reports.

![Restroom detail page showing the facility information and hours](images/current-app/restroom-details.png)

![Restroom detail page contribution panel with Write a Review and Suggest a Correction buttons](images/current-app/detail-contribute.png)

### User Dashboard

Open **My Dashboard**, choose a restroom under **My Favorite Bathrooms**, and select **Save Favorite**. Use a saved card to start a **Quick Report** or **Review** for that restroom, or select **Unfavorite** to remove it. The heart icon in the navigation opens the dashboard. The dashboard also shows your submitted reviews, quick reports, and bathroom requests. You can delete your own reviews and remove your own quick reports there.

![User dashboard showing saved favorites, reviews, quick reports, bathroom requests, and contribution buttons](images/current-app/dashboard.png)

### Reviews

Select **Write Review** on your dashboard and choose a restroom, or open the review form from a restroom detail page. Rate your overall experience, cleanliness, and odor. You can add condition tags, a comment, and an optional JPG, PNG, or WebP photo up to 5 MB with a label. Approved reviews appear on the restroom detail page.

![Review form with a restroom selector and ratings for overall experience, cleanliness, and odor](images/current-app/review.png)

### Quick Reports

Select **Live Report** in the navigation or **Quick Condition Report** on your dashboard. Choose a restroom and a current condition, such as missing soap or a strong odor, then add an optional note. Recent reports appear on the restroom detail page.

![Quick condition report form with a restroom selector, condition options, and a notes field](images/current-app/quick-report.png)

### Propose a New Restroom or Correction

On **My Dashboard**, select **Propose Bathroom / Correction**. Use the new restroom option to propose a location, or choose **Suggest Static Correction** and select an existing restroom. You can also start a correction from the restroom detail page. Provide the details you know, such as floor, room number, amenities, accessibility, opening and closing times, and wayfinding notes. After submitting, check the request status under **My Bathroom Requests**.

![New Restroom Location form with building, floor, hours, and amenities fields](images/current-app/request.png)

![Suggest Static Correction form with an existing restroom selected and fields for proposed hours](images/current-app/correction.png)

### Administration

Open **Admin Queue** to reach the **Site Administration Console**.

- In **Bathroom Addition & Change Requests**, filter by status, open the request details, and approve or reject pending proposals or corrections.
- In **Review Moderation Queue**, search by building or submitter and filter by status. Approve, flag, or delete reviews as needed.
- In **User Account Management**, search by email or filter by account status. Use **Suspend Account** or restore access from the corresponding account row.
- In **Registered Campus Restrooms**, search by building, floor, or room and filter by restroom type or **ADA Only**. Use **Edit** or **Delete** on a record. **Edit Restroom** on a restroom detail page opens the same edit form for that record. Admins can also delete individual photos from the detail page gallery.

![Administration console with summary counts and filters for requests, review moderation, and accounts](images/current-app/admin-console.png)

![Request preview showing the proposed restroom details and opening and closing times](images/current-app/admin-request.png)

![Review moderation panel with status filters, search, and Flag and Delete actions](images/current-app/admin-moderation.png)

![User account management table showing the role, contributions, account status, and Suspend Account action](images/current-app/admin-accounts.png)

![Registered Campus Restrooms table filtered to Campus Center, with Edit and Delete actions](images/current-app/admin-records.png)

![Edit Campus Restroom form populated with an existing restroom record](images/current-app/admin-edit-restroom.png)

Use **Add New Restroom** to register a record. Enter the building and floor, then fill in the available facility details, including opening and closing times if known. Click the map or drag the pin to set the coordinates, or enter latitude and longitude directly.

![Admin registration form with building and floor fields, a campus map for setting coordinates, and accessibility options](images/current-app/admin-add-restroom.png)

## Community Feedback

The project is intended to make it easier for students to find useful and current information about campus bathrooms. Feedback will help us decide which details are most useful, how reports should be moderated, and which filters students use most often.

We received five participant responses. Below is feedback from some of our participants on how we can improve the site.

### Participant 1

This participant found the search feature useful for finding campus restrooms. They suggested adding GPS-based navigation to make it easier to reach restroom locations.

![Participant 1 feedback](images/feedback/participant-1.png)

### Participant 2

This participant submitted a review and a live condition report and said both features worked well. They reported no confusion or failures and suggested allowing multiple conditions to be selected in a single live report.

![Participant 2 feedback](images/feedback/participant-2.png)

### Team Response

We discussed whether to add GPS-based navigation and decided against it because inconsistent GPS tracking would make directions too unreliable. We also noted the suggestion to let users select multiple conditions in a single live report and will consider it as we review the remaining feedback.

## Developer Guide

### Prerequisites

Ensure the following tools are installed and running locally before setting up the project:

- **Node.js** (v20 or later) and **npm**
- **PostgreSQL** running locally

### Installation and Local Setup

1. Clone the [application repository](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder) and install dependencies:

   ```sh
   git clone [https://github.com/manoa-bathroom-finder/manoa-bathroom-finder.git](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder.git)
   cd manoa-bathroom-finder
   npm install
   ```

2. Copy `sample.env` to `.env` and configure the environment variables for local development:

   - `DATABASE_URL`: PostgreSQL connection string for your local database
   - `AUTH_SECRET`: Secret key used by Auth.js for session encryption
   - `AUTH_URL`: Set to `http://localhost:3000`

3. Apply database migrations, generate the Prisma client, seed sample data, and start the development server:

   ```sh
   npx prisma migrate dev
   npx prisma generate
   npm run seed
   npm run dev
   ```

4. Open `http://localhost:3000` to use the local app. The `npm run seed` command runs `src/seed.ts` to populate sample campus restroom records and development accounts defined in `config/settings.development.json` (including standard user `john@foo.com` with password `changeme`).

### Project Structure

- `src/app/` — Next.js App Router pages and API routes (`/bathroom`, `/bathroom/[id]`, `/map`, `/dashboard`, `/admin`, and `/auth/*`).
- `src/components/` — Client-side React components organized by feature (`admin/`, `bathroom/`, `dashboard/`, and `map/`).
- `src/lib/` — Server Actions (`*Actions.ts`), data loaders (`*Data.ts`), Auth.js configuration, restroom hours utilities, and Prisma client helpers.
- `prisma/` — Database schema (`schema.prisma`) and SQL migration history (`migrations/`).
- `src/seed.ts` & `config/` — Database seeding script and default development account/data settings (`settings.development.json`).
- `tests/` — Playwright end-to-end tests for page availability, authentication, and form submissions.

### Modifying the System

- **Database Schema and Seed Data:** Edit `prisma/schema.prisma` to add or update tables and fields, then run `npx prisma migrate dev --name <migration-name>` and `npx prisma generate` to apply the migration and regenerate the Prisma client. To update seeded restrooms or test users, edit `src/seed.ts` or `config/settings.development.json` and re-run `npm run seed`.
- **Pages and Server Logic:** Add or update routes under `src/app/` using Server Components for data fetching (`src/lib/*Data.ts`) and Server Actions (`src/lib/*Actions.ts`) for mutations such as reviews, quick condition reports, favorites, and admin moderation.
- **UI and Interactive Map:** Modify feature-specific interactive components in `src/components/` (for example, `LeafletMap.tsx` for campus map pins and shared-building floor listings, or `AdminDashboardClient.tsx` for moderation workflows).

### Linting and Testing

Before opening a pull request or pushing to `main`, run ESLint and the Playwright test suite locally (matching the GitHub Actions CI workflow):

```sh
npm run lint
npm run playwright
```

Ensure your local PostgreSQL instance is running and seeded before executing Playwright tests.

## Development History

The project began as a proposal for a UH Mānoa restroom locator and tier list. The team prototyped the directory, map, reviews, and reports in HTML, then built the Next.js app with shared data in PostgreSQL. The current app connects the public directory and restroom details with account dashboards and moderation tools.

## Continuous Integration

[![CI](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder/actions/workflows/ci.yml)

The application’s [GitHub Actions workflow](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder/actions) runs linting, builds the app, and runs Playwright end-to-end tests against a seeded PostgreSQL database. The tests cover page availability and workflows such as changing an account password, submitting a condition report or review, and editing a restroom record.

## Example enhancements

* Add directions and complete building hours.
* Add notifications for favorited bathrooms.
* Add charts showing cleanliness and odor over time.
* Add a transparent bathroom tier list.
* Add moderation history and community guidelines.
* Allow facilities staff to respond to reports.

## Team

* [Haoshen Zheng](https://haoshenz.github.io/)
* Kainalu Ishikawa
* Mina Girgis
* Junhong Xiong

[Team Contract](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder.github.io/blob/main/FP%202%20%E2%80%94%20Team%20Contract%20.pdf)
