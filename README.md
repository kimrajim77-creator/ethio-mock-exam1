# Ethio Mock-Exam — Setup Guide

This is the login + protected home page foundation, built with the exact
stack you asked for: HTML/CSS/JS on the front end, PHP + MySQL on the back.

## 1. Install & start XAMPP
1. Open the **XAMPP Control Panel**.
2. Click **Start** next to **Apache** and **MySQL**. Both rows should turn green.

## 2. Place the project in htdocs
1. Find your XAMPP install folder (Windows: `C:\xampp`, Mac: `/Applications/XAMPP`).
2. Copy the whole `ethio-mock-exam` folder into `xampp/htdocs/`.
   Final path should look like: `xampp/htdocs/ethio-mock-exam/index.php`.

## 3. Create (or update) the database

**Fresh install:** In `phpmyadmin`, click **Import**, choose `database/schema.sql`, click **Go**.

**Already had this project running before?** Re-importing won't alter existing
tables. Instead open phpMyAdmin → your database → **SQL** tab and run the
migration block at the bottom of `database/schema.sql` (it's commented, just
copy those statements in).

*(Default XAMPP MySQL has no root password — if yours does, set it in
`includes/config.php`.)*

## 4. Enable AI exam generation (optional but needed for real generation)
Open `includes/config.php` and put your API key here:
```php
define('AI_API_KEY', 'sk-...your key...');
```
This project calls OpenAI's Chat Completions API by default. Until a key is
set, clicking **Generate exam** on an uploaded file will mark it "failed"
with a clear message telling you to add one — it won't pretend to succeed.

PDF uploads also need one Composer package:
```
composer require smalot/pdfparser
```
(.docx and .txt work out of the box with no extra install — DOCX text is
extracted natively.)

## 5. Make sure the uploads folder is writable
The `uploads/` folder needs to be writable by the web server so file uploads
can save. On most local XAMPP setups this works by default; if uploads fail,
right-click `uploads/` → Properties → Security (Windows) or `chmod 755 uploads`
(Mac/Linux).

## 4. Open the project in VS Code
1. In VS Code: **File → Open Folder** → select `xampp/htdocs/ethio-mock-exam`.
2. Install the **PHP Intelephense** extension (optional but helpful for autocomplete).

## 5. Run it
1. In your browser, go to: `http://localhost/ethio-mock-exam/`
2. You'll land on the **login page** (since you're not logged in).
3. Click **Create an account**, register, and you'll be dropped straight
   into the **home page** — which only loads if you're logged in
   (`includes/auth_check.php` enforces this on every protected page).
4. Click **Log out** in the sidebar to confirm it kicks you back to login.

## How the "only after login" logic works
- `includes/auth_check.php` is `require_once`'d at the top of `home.php`.
  It calls `session_start()` and checks `$_SESSION['user_id']`. If it's not
  set, it redirects to `login.php` immediately — nothing on the page ever renders.
- Any new protected page you build later (Generate Exam, Gamification, Chat,
  Profile) should start with the same one line:
  ```php
  require_once 'includes/auth_check.php';
  ```

## What's actually working right now
- **Login / register / logout**, session-gated pages
- **Home** — animated streak/XP/school cards, "My Decks" grid, Study/+Add buttons
- **My Files** — real file upload (PDF/DOCX/TXT/JPG/PNG), saved to disk + database
- **Exam generation** — real AI call once you add an API key (see step 4); extracts
  text from TXT/DOCX natively, PDF needs the Composer package above; images
  (OCR) aren't wired up yet
- **Study** — takes a generated quiz, grades it, awards +10 XP per correct
  answer, updates your correct-answer count live
- **Gamification** — real streak/XP/correct-answer numbers, badges unlock
  automatically as your correct-answer count crosses each threshold
- **Chat** — real direct messages between any two registered users, stored in
  the database, updates every 3 seconds
- **Profile** — avatar picker, followers/following counts, earned badges
- **Notes** — create, view, and delete personal study notes
- **Exercises** — one place to practice generated mock-exam decks
- **Daily Goal** — set a daily question target and track completed questions
- **Challenge** — quick challenge hub for generated decks
- **Friends** — view students, follow/unfollow, and open chat
- **Invite** — referral link (not yet wired to credit XP on signup — see roadmap)

## Known gaps (honest list)
- **Image OCR** (JPG/PNG → text) isn't implemented — needs a separate OCR
  service or library; uploading an image will explain this instead of failing silently.
- **Follow/unfollow buttons** aren't in the UI yet — the `followers` table and
  the counts on Profile are ready for it, but nothing writes to that table yet.
- **Referral signup crediting** — the invite link works, but signing up
  through it doesn't yet award XP to the inviter.
- **Matching-question grading** is order-independent but exact-string based —
  works well as long as the AI's generated definitions are used verbatim.

## Where to keep coding, file by file
| What you're building | File(s) to edit / add |
|---|---|
| A new protected page | Copy `home.php`'s structure, add `auth_check.php` at the top |
| Sidebar links | `home.php` → `.nav-links` |
| Database changes | Add tables to `database/schema.sql`, re-import |
| Shared PHP logic | `includes/functions.php` |
| Styling for a new page | New file in `css/`, linked like `css/home.css` |

## Roadmap for the rest of the brief (suggested build order)
1. **Notes page** — CRUD against the `notes` table (easiest, good next step).
2. **Upload + AI question generation** — file upload into `uploads/`, then
   call an AI API (e.g. OpenAI or Claude API) server-side from PHP with
   `curl`, store generated questions in a new `questions` table.
3. **Answering + auto-grading** — `question_type` field (true_false /
   matching / fill_blank / choose), a `submissions` table, +10 XP per
   correct answer per your spec.
4. **Badges** — check `user_badges` against the `badges` thresholds table
   already in the schema whenever XP/correct-answer count updates.
5. **Gamification page** — streak restore with XP, XP gifting between
   friends, timed exercise mode (30 sec/question).
6. **Followers + chat** — `followers` table already scaffolded; chat needs
   a `messages` table plus either polling (`setInterval` + `fetch`) or
   WebSockets for real-time (polling is far simpler to build first in
   plain PHP/JS).
7. **Invite/referral links** — a `referral_code` column on `users`,
   a link like `register.php?ref=CODE` that credits the inviter on signup.

Building in that order means you always have something working to demo,
even if you run out of time before every feature is done.
