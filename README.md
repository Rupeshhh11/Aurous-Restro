# Aurous Restro

A **mobile-first** website and admin dashboard for **Aurous Restro Lounge**, a restro lounge in Bistupur, Jamshedpur.

**Live:** https://aurous-restro.onrender.com
<!-- The site is on Render's free plan, so the first load can take a few seconds. -->

<p align="center">
  <img src="assets/screenshots/mobile-home.jpg" width="230" alt="Home page on mobile">
  <img src="assets/screenshots/mobile-menu.jpg" width="230" alt="Live menu on mobile">
  <img src="assets/screenshots/mobile-vibe.jpg" width="230" alt="Vibe gallery on mobile">
</p>

---

## Why I built this

Most restaurant websites today look very modern on a PC, but when you open them on a phone they look bad: tiny text, broken layouts, hard to tap. Most customers open a restaurant site on their phone, so I did it the other way round.

- **Mobile first.** The website is designed for the phone screen first. It has a bottom navigation bar, big buttons, and a clean dark theme with an easy flow from browsing the menu to reserving a table.
- **An easy dashboard.** On many websites, the PC dashboard can't control everything shown on the public pages. Here, the dashboard controls the whole website: reservations, menu, tables, billing, gallery, and reviews, all from one place.

---

## Customer side (mobile view)

### Browse

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-home.jpg" width="200"><br><b>Home</b></td>
    <td align="center"><img src="assets/screenshots/mobile-vibe.jpg" width="200"><br><b>Vibe gallery</b></td>
    <td align="center"><img src="assets/screenshots/mobile-menu.jpg" width="200"><br><b>Live menu</b></td>
    <td align="center"><img src="assets/screenshots/mobile-map.jpg" width="200"><br><b>Map</b></td>
  </tr>
</table>

### Scan to order and reserve a table

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-table-setup.jpg" width="160"><br><b>Table setup</b></td>
    <td align="center"><img src="assets/screenshots/mobile-order.jpg" width="160"><br><b>Add to order</b></td>
    <td align="center"><img src="assets/screenshots/mobile-reserve.jpg" width="160"><br><b>Reserve</b></td>
    <td align="center"><img src="assets/screenshots/mobile-pending.jpg" width="160"><br><b>Pending</b></td>
    <td align="center"><img src="assets/screenshots/mobile-confirmed.jpg" width="160"><br><b>Confirmed</b></td>
  </tr>
</table>

**Features**

- Loading screen with animation
- Bottom navigation: Home, Vibe, Menu, Map, Reviews
- Live menu with Veg / Non-Veg and category filters
- Add items to an order and send it to the kitchen
- Scan-to-order setup with table number and access code, or just browse the menu
- Table reservation with name, phone, special occasion, date and time picker, and guest count
- Booking status tracking (Pending, then Confirmed) with the order list, and an option to cancel the visit
- Photo gallery with likes and customer photo upload
- Reviews page
- Instagram and WhatsApp links

---

## Admin dashboard

The dashboard is protected by an admin login and is designed to be simple to use.

<p align="center">
  <img src="assets/screenshots/dashboard-reservations.jpg" width="48%" alt="Reservations">
  <img src="assets/screenshots/dashboard-pos-billing.jpg" width="48%" alt="POS and quick billing">
</p>
<p align="center">
  <img src="assets/screenshots/dashboard-receipt-settings.jpg" width="48%" alt="Bill and receipt settings">
  <img src="assets/screenshots/dashboard-tables.jpg" width="48%" alt="Table management">
</p>
<p align="center">
  <img src="assets/screenshots/dashboard-vibe-banner.jpg" width="48%" alt="Vibe banner settings">
  <img src="assets/screenshots/dashboard-vibe-gallery.jpg" width="48%" alt="Vibe gallery moderation">
</p>

**What the dashboard controls**

| Section | What you can do |
| --- | --- |
| **Reservations** | See today's reservations, completed and cancelled counts, filter by date, confirm or cancel, and add walk-in guests |
| **POS and Quick Billing** | Make bills for dine-in, takeaway, and delivery. Search dishes, filter by category and Veg / Non-Veg, add a discount, and calculate GST and service charge |
| **Live Orders** | See incoming orders from tables |
| **History** | View completed and cancelled reservations |
| **Menu Management** | Add and edit items with name, category, price, description, photo (upload or URL), Veg / Non-Veg, availability, and signature dish |
| **Bill and Receipt Settings** | Set restaurant name, tagline, address, phone, GSTIN, and FSSAI number, with a live receipt preview |
| **Table Management** | Activate a table, get its access code, and link it to a reservation |
| **Reviews** | Manage customer reviews |
| **Vibe** | Set banner photos (up to 4) and description, and approve, delete, or upload gallery photos |

---

## Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python |
| Database | Set up in `database.py` with tables in `models.py` |
| Data validation | `schemas.py` |
| Hosting | Render |

How it was built: The frontend (design, mobile layout, and all pages) was designed and built by me. The backend was built with AI assistance while I was learning Python backend development.

## Project Structure

```
Aurous-Restro/
├── assets/            # images and screenshots
├── index.html         # home page
├── menu.html          # menu page
├── reviews.html       # reviews page
├── dashboard.html     # admin dashboard
├── main.py            # backend entry point and API routes
├── database.py        # database connection
├── models.py          # database tables
├── schemas.py         # request and response formats
├── migrate_db.py      # database migration script
├── fix_db.py          # database fix script
└── requirements.txt   # Python dependencies
```

## Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/Rupeshhh11/Aurous-Restro.git
cd Aurous-Restro

# 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Mac / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the server
uvicorn main:app --reload
```

<!-- Check main.py: this command is for FastAPI. If you use Flask, use `python main.py`. -->

Then open `http://127.0.0.1:8000` in your browser. The admin dashboard is at `/dashboard`.

## What I Learned

- Designing a mobile-first UI instead of shrinking a desktop design
- Building a full-stack app: frontend, Python backend, and database
- Making an admin panel that controls all the content of a website
- Deploying a project on Render and keeping it updated through Git

## Future Improvements

- [ ] Online payments
- [ ] Notifications when a booking is confirmed
- [ ] Multi-language menu (English / Hindi)
- [ ] Analytics for the dashboard

## Author

**Rupesh**
GitHub: [@Rupeshhh11](https://github.com/Rupeshhh11)
