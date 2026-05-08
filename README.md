# Freehospitals

Freehospitals is a healthcare discovery website built to help users find doctors and affiliated hospitals across India, submit contact requests, and allow an internal admin team to manage listings, enquiries, and analytics.

## Project Summary

The platform is designed for three core use cases:

1. Public users can search for doctors by specialty, state, city, hospital or clinic, language, and availability.
2. Public users can search affiliated hospitals and submit request forms for follow-up.
3. Admin users can manage doctors, hospitals, enquiries, permissions, and reporting from a custom admin panel.

The current experience is Hindi-first, with English also available through a language switcher.

## Key Features

- Doctor listing and search
- Affiliated hospital listing and search
- Hindi and English language support
- Guided "Help me find doctor" form
- Request contact forms for doctors and hospitals
- Custom admin panel for content and lead management
- Super admin and sub-admin access control
- Admin analytics and "Needs Attention" views
- Request tracking workflow
- CSV / backup-ready JSON data storage
- Email notifications for new enquiries
- Optional WhatsApp notification support for admins

## Public Website Pages

- Home / Doctor search page
- Affiliated hospitals page
- Doctor profile modal/detail experience
- Hospital detail pages
- Privacy Policy page
- Terms page

## Admin Panel Features

- Secure admin login
- Super admin account with full access
- Sub-admin creation and permission-based access
- Doctor management
- Hospital management
- Request / enquiry management
- Analytics dashboard
- Needs Attention dashboard
- Data import / export / backup support

## Tech Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript

### Backend

- Node.js
- Native Node HTTP server (`server.js`)
- File-based JSON storage

### Data Storage

- `data/doctors.json`
- `data/hospitals.json`
- `data/contact-requests.json`
- `data/admin-users.json`
- `data/analytics-events.json`
- `data/users.json`

### Email / Messaging Integrations

- [Resend](https://resend.com/) for enquiry email delivery
- Twilio WhatsApp support is wired in and can be enabled with credentials

## Current Architecture

This project does not use a database yet. It currently uses:

- static frontend pages
- a custom Node.js backend
- local JSON files for application data

This makes the project lightweight and easy to host, while still giving admin control over listings and requests. For a larger production rollout, the next recommended step would be moving to a database such as PostgreSQL, Supabase, Firebase, or MongoDB.

## Main Project Files

- `index.html` - doctor discovery website
- `hospitals.html` - affiliated hospitals listing
- `app.js` - doctor page frontend logic
- `hospitals.js` - hospital page frontend logic
- `styles.css` - shared styling
- `server.js` - backend server and APIs
- `admin.html` - admin panel UI
- `admin.js` - admin panel logic
- `admin-login.html` - admin login page
- `admin-login.js` - admin login logic

## Environment Variables

The project uses a `.env` file for runtime configuration.

Typical variables include:

```env
PORT=3000
CONTACT_TO=freehospitalindia@gmail.com
CONTACT_FROM=Freehospitals <noreply@freehospital.in>
ADMIN_PASSWORD=Red2blue
ADMIN_WHATSAPP_TO=+917838883008

RESEND_API_KEY=your_resend_api_key

TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_FROM=
```

## Enquiry Flow

When a user submits a doctor or hospital enquiry:

1. The request is saved in the local data store.
2. The request becomes visible inside the admin panel.
3. An email notification is sent to the configured admin email through Resend.
4. Optional WhatsApp notification support can also be enabled for the admin team.

## Branding

The site currently uses:

- custom Freehospitals logo
- custom favicon
- Hindi-first public UI

## Hosting

The site is suitable for deployment on Node-compatible hosting such as:

- Hostinger Node.js hosting
- VPS / cloud server
- other Node-enabled hosting platforms

Because the site uses a custom Node server, it should be deployed as a Node application rather than as plain static hosting.

## Recommended Next Production Improvements

- Move JSON storage to a database
- Add image upload storage (Cloudinary / S3 / Supabase Storage)
- Add stronger audit logs
- Add role-based admin hierarchy for larger teams
- Add automated backups
- Add error logging and monitoring
- Add production email / WhatsApp delivery monitoring

## Local Development

### Requirements

- Node.js 20 or higher

### Start the project

```bash
npm start
```

### Run syntax checks

```bash
npm run check
```

## Current Version Notes

This build includes:

- simplified public menu
- Hindi-first experience
- doctor and hospital discovery
- contact request workflows
- super admin and sub-admin support
- client branding and favicon
- email-ready enquiry notifications

---

If needed, this document can also be turned into a shorter client handoff summary or a more technical deployment document.
