# Product Context

## Why This Project Exists
Devbhoomi Global Services needs a simple online form to capture job applicant enquiries across India. The portal replaces manual/offline registration with a digital, self-service flow.

## User Flow
1. `index.html` — Landing page with company branding and "Apply Now" CTA
2. `apply.html` — Intermediate page with "Enquiry Now" CTA
3. `enquiry.html` — Main registration form; on submit, data is saved to Firestore

## Target Users
- Job seekers across all Indian states and union territories
- HR team (views submissions via Firebase Console)

## UX Goals
- Mobile-friendly, centered card layout
- Minimal friction: single-page form, no login required
- Instant feedback via browser `alert()` on success or failure
