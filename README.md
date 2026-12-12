# BEC Examination Billing System

A web-based system that automates the calculation of remuneration for theory and practical exam evaluators at Basaveshwar Engineering College, Bagalkote. Evaluator details are entered once, and the payable amount is calculated and displayed instantly.

🔗 **Live Demo:** <your-hosted-website-link>

---

## Problem Statement

Evaluator billing is usually done on paper or in spreadsheets. This causes calculation errors, inconsistent totals, repeated verification and delayed payments. This project replaces manual billing with an automated, accurate and consistent calculation system.

## Objectives

- Eliminate manual calculation errors in evaluator billing
- Automatically compute remuneration from the entered evaluation details
- Display the final payable amount clearly and instantly
- Keep billing consistent across theory and practical evaluations
- Reduce administrative workload

## Features

- Exam type selection: Theory or Practical
- Evaluator data entry with input validation
- Automatic remuneration calculation (valuation charge, reviewer charge, TDS, DA, TA)
- Instant display of net payable amount
- Storage and viewing of theory and practical billing records
- List of theory and practical examiners with individual details
- Admin panel to add users and add, edit or delete examiner records
- Login-based access to billing features

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Django |
| Database | <SQLite / MySQL / PostgreSQL> |
| Hosting | <Render / PythonAnywhere / other> |

## Billing Logic

**Theory:** `Valuation Charge = No. of Scripts × Rate per Script` (plus reviewer charge, if applicable)

**Practical:** `Amount = No. of Batches × Rate per Batch`

For both:

```
Amount after TDS = Amount − TDS (10%)
Net Payable      = Amount after TDS + Daily Allowance (DA) + Travel Allowance (TA)
```

**Example (Theory):** 40 scripts × ₹30 = ₹1200 → TDS ₹120 → ₹1080 + DA ₹625 + TA ₹350 = **₹2055**

## Screenshots

| Home | Theory Entry | Practical Entry |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Theory](docs/screenshots/theory_entry.png) | ![Practical](docs/screenshots/practical_entry.png) |

| Theory Records | Practical Records | Admin Panel |
|---|---|---|
| ![Theory Records](docs/screenshots/theory_records.png) | ![Practical Records](docs/screenshots/practical_records.png) | ![Admin](docs/screenshots/admin.png) |

## Project Structure

```
bec-examination-billing-system/
├── manage.py
├── requirements.txt
├── billing_project/     # settings, urls, wsgi
├── myapp/               # models, views, forms, admin, urls
├── templates/
├── static/
└── docs/                # report, flowcharts, screenshots
```

## Installation and Setup

**Prerequisites:** Python 3.9+ and pip

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd bec-examination-billing-system

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations
python manage.py migrate

# 5. Create an admin user
python manage.py createsuperuser

# 6. Run the server
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser. The admin panel is at `/admin/`.

## Usage

1. Open the home page and select **Theory Examination** or **Practical Examination**.
2. Fill in the evaluator details and billing parameters, then submit.
3. The net payable amount is calculated and displayed.
4. Use **More Options** to list examiners or view stored records.
5. Admins log in at `/admin/` to manage users and examiner records.

**Demo admin login:** `<username>` / `<password>`

## Testing

Unit, integration, system, validation, user acceptance and performance testing were done. Ten manual test cases (TC01 to TC10) covered login validation, billing input, calculation accuracy and record storage. All passed.

## Future Scope

- Configurable billing rules and rates without code changes
- Department-wise billing support
- Historical billing reports and comparison
- Role-based access control
- Integration with accounting systems
- Scalability for large volumes of billing data

## Team

| Name | USN |
|---|---|
| Preksha B. Angadi | 2BA23CS072 |
| Srushti B. Ramnayak | 2BA23CS107 |
| Ranjitha H. Talawar | 2BA23CS078 |
| Veena S. Bagewadi | 2BA22CS117 |

**Project Guide:** Prof. J. M. Hurakadli
**Co-ordinator:** Prof. B. S. Malapur
**HOD:** Dr. V. B. Pagi

Department of Computer Science and Engineering, Basaveshwar Engineering College, Bagalkote (affiliated to VTU, Belagavi), 2025-26.

## License

This project was developed as an academic mini-project. Licensed under the MIT License.
