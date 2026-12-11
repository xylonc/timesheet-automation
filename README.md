# Service Management System

A Django prototype for a Singapore IT field-service company. Technicians go on site to fix customers' computers and write up a service report; the office then retypes that report into separate software to produce the invoice. This project puts the service report in one system so it can flow into the documents that follow without being keyed in twice.

**Status:** prototype, built and delivered to the client in 2026. Not deployed in production. See [What's built and what isn't](#whats-built-and-what-isnt).

## The problem

The manual process today:

1. A customer calls. The office takes their details and checks which technician is free.
2. The technician goes on site, fixes the issue, and fills in a form: the problem, the steps taken, the location and the hours spent.
3. The form is sent back and the office types it into their document software to issue an invoice, which the customer signs.

Step 3 is the waste: information the technician already wrote down gets retyped by hand, which costs time and invites copying mistakes. The full context, goals and threat model are in [design-v2.md](design-v2.md).

## Design decisions

### The report lifecycle is a state machine, enforced in one place

A service report moves through six states:

```mermaid
stateDiagram-v2
    [*] --> Dispatched
    Dispatched --> Submitted: technician fills in the job
    Dispatched --> Cancelled: customer cancels
    Submitted --> Approved: admin checks and approves
    Approved --> Emailed: sent to customer
    Emailed --> Signed: signed copy returned
    Signed --> [*]
    Cancelled --> [*]
```

Every status change goes through one method, `ServiceReport.transition_to()` in [service_reports/models.py](service_reports/models.py). It checks two things, in this order:

1. **Is the move on the graph?** The allowed moves live in one table, `ALLOWED_TRANSITIONS`. Anything not in it, such as jumping from Dispatched straight to Signed, raises `InvalidTransition`.
2. **Is this move allowed right now?** Each target state can have a precondition check. For example, a report can't be submitted until the issue, actions taken, equipment serial and times are filled in, and only an admin can approve. A failed check raises `TransitionNotAllowed`.

The two exceptions are kept separate on purpose: one means the request is impossible, the other means it's possible but not yet, or not by you.

The approve button ([service_reports/views.py](service_reports/views.py)) loads the report with `select_for_update()` inside a transaction before calling `transition_to()`. That locks the row on databases that support it, so two admins clicking Approve at the same moment can't both read "Submitted" and both approve it. SQLite has no row locks and instead locks the whole database for each write, so the lock really comes into play once this runs on PostgreSQL.

Why one method instead of setting `report.status = ...` wherever it's needed: if status can be changed from many places, every one of them has to remember every rule, and one forgotten check produces a report that skipped approval. With one choke point, the rules live in one place and can be tested in one place.

### Access control is default-deny

Two layers, both in [core/](core/):

- **Which pages you can open.** `RoleRequiredMiddleware` looks up every request's view in `ROLE_RULES` ([core/permissions.py](core/permissions.py)). A view that isn't listed is refused, so a new page is locked until someone deliberately opens it up. Forgetting to add a rule fails safe.
- **Which rows you can see.** Each model has a `visible_to(user)` query. Admins see everything; a technician only sees their own reports, and only the customers they've been sent to.

Roles are Django groups (`Admin`, `Technician`), created by a data migration so a fresh database always has them.

## What's built and what isn't

| Area | State |
|---|---|
| Customers, technicians, service reports (create and list) | Built |
| Login, logout, password reset | Built |
| Role-based, default-deny page access | Built and tested |
| Per-user row visibility (`visible_to`) | Built and tested |
| Report state machine and its preconditions | Built and tested at the model level |
| Approve button in the report list | Built, admin-only, POST-only |
| Buttons for the other transitions (submit, email, sign, cancel) | Not built yet |
| Invoices | Not built (the `invoices` app is an empty placeholder) |
| Emailing reports, attaching signed PDFs | Not built |
| Telegram bot for technicians to submit from site | Not built (technicians have a `telegram_id` field ready for it) |
| PostgreSQL | Planned; the prototype runs on SQLite |

## Running it locally

Requires Python 3.12+.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Settings are read from a `.env` file in the project root (it's in `.gitignore`, so it's never committed). Create one with:

```
DJANGO_SECRET_KEY=any-long-random-string-for-local-use
DJANGO_DEBUG=True
```

`DJANGO_DEBUG=True` is needed locally because `ALLOWED_HOSTS` is empty, and Django refuses to start with debug off and no allowed hosts.

```bash
python manage.py migrate        # also creates the Admin and Technician groups
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000 and log in.

Run the tests:

```bash
python manage.py test
```

The tests cover the login and role middleware, per-user visibility, every edge of the state-machine graph, a check that every precondition name points at a real method, the submit preconditions, and the approve view returning 404 for a report that doesn't exist.

## What I learned

My first version missed what the client had in mind, because wherever the requirements had gaps I filled them with my own assumptions. After their feedback I changed how I worked: I walked them through my thinking, asked what they expected, and showed small pieces before building the next one. The meetings after that went much better.
