# EduSmart

**Student information and learning management for universities**

EduSmart connects the course catalog, enrollment, coursework, grading and student billing. An administrator can open a semester, assign an instructor and reserve seats. A teacher can then grade submissions, and students can view their own results.

**[Watch the 24-second product tour](media/edusmart-tour.mp4)** · [Academic workflow](#academic-workflow) · [Billing sandbox](#billing-sandbox) · [Architecture](#architecture)

![Semester management in EduSmart with eight study terms and registration status](media/semesters.png)

## Academic workflow

The sample Computer Science and Engineering degree has **8 semesters** and **155.5 credits**. The catalog contains 62 scheduled entries and 12 elective options. Students choose from the elective pool without counting all 12 options toward their degree.

| Step | What happens in EduSmart |
| --- | --- |
| Plan | Departments maintain a shared course catalog. A curriculum assigns courses to recommended semesters. |
| Register | Each offering has a teacher and seat limit. A pending enrollment reserves a seat until an administrator confirms or cancels it. |
| Submit | Confirmed students can submit coursework before the deadline. |
| Assess | The assigned instructor can review submissions, record scores and issue final grades. |
| Review | Students can read their transcripts. Instructors can check enrollment and grading totals for their offerings. |

![Course catalog with course codes, fractional lab credits and recommended terms](media/catalog.png)

## Billing sandbox

The tour follows a **BDT 12,500** example. An administrator finds a student by ID, creates an invoice and records a simulated payment. The outstanding balance drops to zero. Partial payments are supported, and retrying a payment with the same request ID avoids a second charge in the ledger.

![Creating an invoice for a fictional student in semester 1-1](media/invoice.png)

Each student has a separate invoice sequence. Downloadable invoices and payment confirmations include the university name and address. A confirmation includes an email draft for manual delivery.

**Demo boundaries.** The screenshots and video use fictional records. Payments are simulated. Email and SMS are previews. No money moves and no messages are delivered by the sandbox.

## Architecture

```mermaid
flowchart TD
    UI["Browser · Record manager and API reference"] --> API["FastAPI · Role-based access"]
    API --> A["Academic records and coursework"]
    API --> B["Billing sandbox"]
    API --> R[("Redis · Sessions")]
    A --> DB[("PostgreSQL")]
    B --> DB
    B --> W["Background document rendering"]
    W --> DB
```

| Layer | Technology |
| --- | --- |
| Interface | HTML, CSS, JavaScript, Swagger UI |
| Application | Python, FastAPI, Pydantic |
| Data | PostgreSQL, SQLAlchemy, Alembic, Redis |
| Documents and testing | ReportLab, pytest, browser workflow checks |

## Roadmap

- Connect a payment provider and verify transaction callbacks.
- Add email and SMS delivery with automatic retries.
- Prepare deployment automation, monitoring and production security checks.

## About this repository

This public showcase contains project documentation and demo media. The EduSmart application source and development history are private.

Created by [PandaWithaPC](https://github.com/PandaWithaPC).
