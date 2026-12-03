# Employee Status Badge — Documentation

**Module:** Employee Analytics Dashboard (`employee_analytics_dashboard`)
**Odoo version:** 19
**Audience:** Administrators, HR managers, Project managers

---

## 1. Purpose

Every employee card on the dashboard shows a **status badge** next to the employee's name. It tells you at a glance whether the employee is working in Odoo, idle, offline, or on approved leave.

## 2. The four statuses

| Status | Colour | Meaning |
|---|---|---|
| **Active** | 🟢 Green | The employee is online in Odoo and considered active. |
| **Away** | 🟠 Orange | The employee is logged in, but Odoo reports their presence as away (the session has been idle). |
| **Offline** | ⚫ Grey | Odoo reports the employee as offline and no approved leave applies. |
| **On Leave** | 🔵 Blue | The employee has an approved leave that covers the current date and time. |

## 3. How the status is decided

The status is checked in this order. The first rule that matches wins.

1. **On Leave:** an approved leave covers the current date and time. This wins even if the employee is online.
2. **Active:** the employee's Odoo presence is online.
3. **Away:** the employee's Odoo presence is away.
4. **Offline:** anything else.

Only leave requests with the status **Approved** count. Draft, refused and cancelled leaves are ignored.

## 4. How to see it

1. Open the **Employee Analytics** app.
2. Click **Dashboard** in the left sidebar.
3. In **Grid view**, find the employee card. The badge is on the same row as the employee name, to the right of it.

> The badge is shown on the grid cards. The status is calculated each time the dashboard loads, so refresh the dashboard to get the latest status.

## 5. Where the data comes from

| Information | Source in Odoo |
|---|---|
| Online / away / offline | The presence status of the user linked to the employee |
| On leave | Approved leave requests in the **Time Off** app |

## 6. Notes and limitations

- An employee **without a linked user** always shows **Offline**, because Odoo has no presence for them.
- An employee who is **checked in through Attendance** but has **no Odoo tab open** shows **Offline**. The badge reflects Odoo presence, not attendance.
- A **full-day leave** is stored with working hours (for example 08:00 to 17:00). Outside those hours, the employee shows their normal presence status instead of **On Leave**.
- Long employee names are shortened with `...`. Hover over the name to see the full name.
