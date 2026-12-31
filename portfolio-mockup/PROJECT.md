# Sanctuary HRIS

A web application for managing employee attendance at a gaming house (game streaming studio). Staff clock in with **face recognition** and a **GPS check**, managers schedule shifts and approve leave, and leadership gets monthly reports they can export. The UI carries the company brand "DULUPAJA HRIS Enterprise".

![Hero](mockups/00-hero.png)

| | |
|---|---|
| **Type** | Web application (frontend), consuming a PHP REST API |
| **Users** | 5 roles: C-Level, HRD Manager, Technical Manager, Team Leader, Staff |
| **Size** | 29 HTML files, 12 CSS files, plain JavaScript modules |
| **Build tooling** | None. No bundler and no framework |
| **Repository** | `hris-frontend` (182 commits) |

---

## 1. The problem

A gaming house runs around the clock. People work rotating shifts, including overnight, so a normal 9-to-5 time sheet does not fit. The company needed to:

- know that a person is physically at the office, and that it is really that person, not a friend clocking in for them;
- handle a repeating shift rotation without building every schedule by hand;
- route leave requests to the right approver depending on who is asking;
- give management a reliable monthly record they can audit and export.

## 2. The solution

Sanctuary HRIS covers the full loop: onboarding, daily attendance, scheduling, leave, and reporting. It has a separate experience for each role, so a staff member sees a clock-in card while the C-Level sees company-wide numbers.

### Core features

**Face and location verified attendance**
Each employee registers five face samples (front, left, right, up, front again). At clock-in the browser compares the live face to the stored samples using face-api.js and accepts a match below a Euclidean distance of 0.5. It then checks that the GPS position is within 50 m of the office using the Haversine formula. A failed check does not block the clock-in. It is recorded as `invalid` so HR can audit it later.

**Two sessions per shift, no clock-out**
Shifts are tracked as two sessions: one at the start and one after the break. Lateness is flagged after 15 minutes.

**Shift rotation and scheduling**
Staff and team leaders follow a repeating rotation of 2 morning, 2 afternoon, 2 night and 2 days off. HRD and Technical managers have fixed weekday shifts. Schedules can be created from a calendar, in bulk, or imported from Excel. Past dates are locked.

**Leave management with an approval chain**
Annual, sick, permit and leave of absence requests. Staff and team leaders are approved by HRD. HRD and Technical managers are approved by C-Level. Sick leave takes a doctor's letter.

**Reports with export**
Attendance, leave, employees and shift reports, each with filters, summary footers and XLSX or PDF export.

**Role-based access**
The sidebar, dashboards and API calls change with the role. Routes are guarded on every page.

---

## 3. Screens

### Sign in
![Login](mockups/01-login.png)

### Executive dashboard
![C-Level dashboard](mockups/02-dashboard-clevel.png)

### Staff dashboard
![Staff dashboard](mockups/03-staff-dashboard.png)

### Attendance report
![Attendance report](mockups/04-attendance-report.png)

### Employee management
![Employee management](mockups/05-employee-management.png)

### Leave requests
![Leave requests](mockups/06-leave-request.png)

### Leave report
![Leave report](mockups/07-leave-report.png)

### Shift schedule
![Shift schedule](mockups/08-shift-schedule.png)

### Shift report
![Shift report](mockups/09-shift-report.png)

### Team hub
![Team hub](mockups/10-team-hub.png)

### Attendance for managers
![Attendance manager](mockups/11-attendance-manager.png)

Full-size, unframed screenshots are in [`screenshots/`](screenshots/). Names and emails in every image were replaced with fictional ones.

---

## 4. Roles and what each one sees

| Role | Clocks in | Dashboard | Can manage | Leave approved by |
|---|---|---|---|---|
| C-Level | No | Company overview | Everything, approves manager leave | n/a |
| HRD Manager | Yes, fixed 10:00–18:00 weekdays | Admin summary | Employees, shifts, leave for staff and team leaders | C-Level |
| Technical Manager | Yes, fixed 13:00–21:00 weekdays | Admin summary | Views employees, shifts and reports | C-Level |
| Team Leader | Yes, rotating shifts | Team attendance | Own team view | HRD |
| Staff | Yes, rotating shifts | Personal session, shift, leave quota | Own requests | HRD |

## 5. Tech stack

**Frontend (this repository)**

| Area | Choice |
|---|---|
| Markup and styling | HTML5, hand-written CSS (12 stylesheets, no CSS framework) |
| Logic | Vanilla JavaScript (ES5 style), `fetch` API, no framework and no build step |
| Face recognition | face-api.js 0.22 with SSD MobileNet v1, 68-point landmarks and the face recognition net (128-dimension embeddings) |
| Location | Browser Geolocation API and the Haversine formula |
| Camera | `getUserMedia` for face capture in the browser |
| Auth | JWT stored in `localStorage`, sent as a Bearer header |
| Dev server | Small Node.js static server (port 3000) with a clean-URL route map and `.env` loading |
| Exports | Authenticated `fetch` to a blob download (XLSX and PDF) |

**Backend (separate service, consumed by this app)**

| Area | Choice |
|---|---|
| Language | PHP 8 (native, no framework) with PDO |
| Database | MySQL |
| Auth | JWT via `firebase/php-jwt` |
| Structure | Route → thin Controller → thick Service → Model |

## 6. How the frontend is organised

There is no framework, so the structure does the work. Each feature is split into three layers:

```
assets/js/
  fetch/    API calls only. Return { success, data, error }.
  render/   Data shaping only. Return plain objects. No HTML, no DOM.
  api.js    apiRequest(), list/single/meta extractors, guardRoute()
  sidebar.js  injects the sidebar and navbar, applies role visibility
pages/      One HTML file per screen. The page script wires fetch + render + DOM.
```

Patterns worth pointing out:

- **One request wrapper.** `apiRequest()` adds the token, parses the response and returns a predictable shape, so every page handles errors the same way.
- **Route guard per page.** `guardRoute([...roles])` redirects anyone whose role does not match.
- **Shared components without a framework.** The sidebar and navbar are HTML partials injected at load, with role-based menu visibility handled in one place.
- **Safe rendering.** Values that come from the API are passed through an HTML escape helper before they reach `innerHTML`.
- **Authenticated downloads.** Exports use `fetch` with the auth header and a blob, because `window.open()` cannot send the token.
- **Navigation state.** Detail pages receive their id through `sessionStorage` and clear it on read, so state does not leak between pages.

## 7. Notable engineering decisions

1. **Failed verification is recorded, not blocked.** In a shift business, an employee with a bad camera angle should not be locked out of clocking in. The record is flagged `invalid` and surfaced in the attendance report for audit.
2. **Session-based attendance.** Two clock-ins per shift model the real working day and the break, and avoid the ambiguity of overnight clock-out times.
3. **Face matching in the browser.** Embeddings are computed and compared client-side, so the server does not run face recognition. The clock-in photo is still attached to the attendance record as audit evidence.
4. **No build step.** The project stays easy to run and to read: `node server.js` and open the browser. The trade-off is hand-managed script order and no tree shaking.
5. **Rotation handled by data.** Shifts are stored per employee per day with a day-off flag and an override flag, which lets HR adjust a single day without regenerating a whole month.

## 8. Run it locally

```bash
# 1. Configure the API address
echo "URL_LOCAL=http://localhost:8000" > .env

# 2. Start the static server
node server.js        # or: npm start

# 3. Open
http://localhost:3000
```

The PHP API must be running on port 8000.

---

## 9. Role and contribution

_Add your own part here before publishing: which modules you built, what you owned end to end, and the outcome (for example the attendance report with split PDF export and the detail modal with face photo and map)._
