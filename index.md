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

The screenshots below show the running app with sample data. The sample restroom details and reviews are for demonstration.

### Landing Page

Use **All Bathrooms** to browse the directory, **Interactive Map** to open the campus map, or **Sign in** to access your dashboard.

![Manoa Bathroom Finder landing page with navigation, a sign-in button, and a campus photo](images/current-app/landing.png)

Campus photo by Travis Thurston, licensed under CC BY-SA 3.0. [Original photo](https://commons.wikimedia.org/wiki/File:UniversityHawaiiManoaCampusRoundtop.jpg) · [License](https://creativecommons.org/licenses/by-sa/3.0/)

### Sign-in Page

Sign in with an email address and password. If you need an account, select **Sign up**.

![Sign-in page with email and password fields and a sign-up link](images/current-app/sign-in.png)

### Bathroom Directory

Search by building, floor, room, amenity, or notes. Narrow the results by restroom type, stall count, renovation year, recent condition report, or listed accessibility. You can also sort by rating and open a result for more details.

![Campus bathroom directory showing the search bar, filters, and restroom cards](images/current-app/directory.png)

### Interactive Map

Pan and zoom the Leaflet campus map. Below it, **Find a Restroom** lets you search by building, filter by amenity or accessibility, and open a restroom record. The map itself currently has a placeholder marker.

### Bathroom Details

The detail page shows the building, floor, room number, closing time, restroom type, stall count, renovation year, accessibility, and amenities when recorded. It shows overall, cleanliness, and odor scores from approved reviews alongside recent condition reports.

![Restroom detail page with a closing time, community rating, approved review, and condition report](images/current-app/restroom-details.png)

### User Dashboard

Use **My Dashboard** to save a favorite, review your activity, or propose a new restroom or correction.

![User dashboard showing saved favorites, reviews, quick reports, bathroom requests, and contribution buttons](images/current-app/dashboard.png)

### Reviews

Select **Write Review** on your dashboard, choose a restroom, and rate your overall experience, cleanliness, and odor. You can also add condition tags and a comment.

### Quick Reports

Select **Quick Condition Report** on your dashboard to report a current condition, such as missing soap or a strong odor. Choose the restroom and a condition, then add an optional note.

![Quick condition report form with a restroom selector, condition options, and a notes field](images/current-app/quick-report.png)

### Administration

Administrators can add, edit, or remove restroom records, moderate reviews, approve or reject new restroom and correction requests, and suspend or restore accounts.

![Administration dashboard with controls for restroom records, reviews, requests, and users](images/current-app/admin.png)

## Community Feedback

The project is intended to make it easier for students to find useful and current information about campus bathrooms. Feedback will help us decide which details are most useful, how reports should be moderated, and which filters students use most often.

We have received two participant responses so far. Additional feedback will be added as it is collected.

### Participant 1

This participant found the search feature useful for finding campus restrooms. They suggested adding GPS-based navigation to make it easier to reach restroom locations.

![Participant 1 feedback](images/feedback/participant-1.png)

### Participant 2

This participant submitted a review and a live condition report and said both features worked well. They reported no confusion or failures and suggested allowing multiple conditions to be selected in a single live report.

![Participant 2 feedback](images/feedback/participant-2.png)

### Team Response

We have recorded GPS-based navigation and multiple-condition live reports as suggested improvements. These suggestions have not yet been implemented. We will review the remaining feedback before deciding which changes to prioritize.
## Developer Guide

Clone the [application repository](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder) and create a local PostgreSQL database. From the app checkout, copy `sample.env` to `.env`, set `DATABASE_URL` to the new database, and configure `AUTH_SECRET` and `AUTH_URL` for local development. Then run the following commands.

```sh
npm install
npx prisma migrate dev
npx prisma generate
npm run seed
npm run dev
```

Open `http://localhost:3000` to use the local app. The seed command adds development accounts and sample restroom records.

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

[Team Contract](https://docs.google.com/document/d/1HAmrxqY5iD_ex8r_4eDPRyNtqC99hyQi__yDae6Tv88/edit?usp=sharing)
