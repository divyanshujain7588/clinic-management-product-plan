---
hide:
  - navigation
---

# Clinic Management App: Product Plan

<p class="hero-meta">Version <strong>v1.1.0</strong> · Status <strong>Planning</strong> · Abhi sirf plan hai, app nahi bana</p>

One app that connects the **3 main users of a clinic**: the **Receptionist**, the **Doctor** and the **Patient**.
It covers the full patient journey in one place: registration → appointment → consultation → prescription → bill → reminders → follow-up.
Patients can visit the clinic, or consult from home over audio, video or chat.

## How the 3 panels connect

```mermaid
flowchart LR
    R["Clinic Panel<br/>Receptionist"] <--> S[("One common system")]
    D["Doctor Panel<br/>Doctor"] <--> S
    P["Patient Panel<br/>Patient"] <--> S
```

When something changes in one panel (for example, an appointment is booked), the other two panels update instantly.

## The 3 panels and their features

<div class="grid cards" markdown>

-   :material-desk: **1. Clinic Panel (Receptionist)**

    ---

    - Dashboard: today's appointments, arrivals, pending bills
    - Register new patients
    - Search existing patients (mobile, name, patient ID)
    - Book appointments from the doctor's calendar
    - Reschedule or cancel appointments
    - Billing and invoice generation
    - Book follow-up appointments
    - Appointment reminders (sent automatically)
    - Handle patient queries
    - Coordinate with the doctor
    - Queue management: kaun pehle, kaun baad mein

-   :material-stethoscope: **2. Doctor Panel (Doctor)**

    ---

    - Dashboard: today's overview
    - Set availability (timings, breaks, leave)
    - Manage appointments
    - View new and existing patients
    - Patient medical history
    - Write diagnosis
    - Revenue and collection dashboard
    - Audio consultation
    - Video consultation
    - Chat consultation
    - Digital prescription
    - Coordinate with the receptionist
    - Live queue: call the next patient

-   :material-account-heart: **3. Patient Panel (Patient)**

    ---

    - Login and sign-up with mobile OTP `new`
    - Book appointments directly `new`
    - Cancel or reschedule appointments `new`
    - Join audio, video or chat consultations `new`
    - View and download prescriptions `new`
    - Upload medical reports `new`
    - Bills and payment history `new`
    - Medicine reminders
    - Follow-up reminders
    - Message the doctor
    - Message the receptionist
    - Ratings and feedback

</div>

> `new` = not in the founder's original list. The patient panel was incomplete, so we added these essential features.

## Workflows

Yeh dikhata hai ki features ek panel se doosre panel tak kaise flow karte hain.

### 1. Complete patient journey

The full journey from start to finish, and which panel handles each step.

```mermaid
flowchart TD
    subgraph PP["Patient Panel"]
        A1["Patient signs up with mobile OTP"]
        A2["Books an appointment"]
        A9["Gets prescription, bill and reminders"]
        A10["Gives rating and feedback"]
    end
    subgraph CP["Clinic Panel"]
        B1["Receptionist registers walk-in patient"]
        B2["Books appointment for the patient"]
        B3["Checks in the patient and adds to queue"]
        B8["Generates invoice and records payment"]
        B9["Books follow-up appointment"]
    end
    subgraph DP["Doctor Panel"]
        C1["Doctor sees appointment in schedule"]
        C4["Calls next patient from queue"]
        C5["Consultation in clinic or online"]
        C6["Writes diagnosis"]
        C7["Issues digital prescription"]
        C8["Recommends follow-up"]
    end
    A1 --> A2 --> C1
    B1 --> B2 --> C1
    C1 --> B3 --> C4 --> C5 --> C6 --> C7 --> B8
    C7 --> C8 --> B9
    B8 --> A9 --> A10
```

### 2. Appointment booking

The patient books it themselves, or the receptionist books it for them.

```mermaid
sequenceDiagram
    participant P as Patient Panel
    participant R as Clinic Panel
    participant S as System
    participant D as Doctor Panel
    alt Patient books it
        P->>S: Choose doctor, type and time slot
    else Receptionist books it
        R->>S: Search patient and pick a free slot
    end
    S->>S: Lock the slot so it cannot be double booked
    S-->>D: Appointment added to doctor schedule
    S-->>R: Appointment shows on dashboard
    S-->>P: Booking confirmed via SMS and app
    Note over S,P: Reminder sent automatically before the appointment
```

### 3. Clinic visit: check-in to payment

```mermaid
sequenceDiagram
    participant P as Patient
    participant R as Clinic Panel
    participant D as Doctor Panel
    P->>R: Arrives at the clinic
    R->>R: Check-in and add to queue
    R-->>D: Patient arrived and waiting
    D->>D: Call next patient from queue
    D->>D: Consultation, diagnosis and notes
    D->>D: Issue digital prescription
    D-->>R: Consultation completed
    D-->>P: Prescription appears in Patient Panel
    R->>R: Generate invoice and record payment
    R-->>P: Bill appears in Patient Panel
    Note over P: Medicine reminders start from the prescription
```

### 4. Online consultation: audio, video or chat

```mermaid
sequenceDiagram
    participant P as Patient Panel
    participant S as System
    participant D as Doctor Panel
    P->>S: Book an online appointment
    S-->>P: Reminder with join link
    D->>S: Start consultation at the scheduled time
    S-->>P: Doctor is ready, join now
    P->>D: Audio, video or chat consultation
    alt Connection fails
        S-->>P: Retry, switch to audio, or reschedule free
    end
    D->>S: Diagnosis and digital prescription
    S-->>P: Prescription and bill in Patient Panel
```

### 5. Follow-up

```mermaid
flowchart LR
    F1["Doctor recommends follow-up<br/>e.g. after 7 days"] --> F2["Patient gets follow-up reminder"]
    F2 --> F3{"Who books it?"}
    F3 -->|"Patient"| F4["Books from Patient Panel"]
    F3 -->|"Receptionist"| F5["Books from Clinic Panel"]
    F4 --> F6["Added to doctor schedule"]
    F5 --> F6
```

### 6. Patient query and doctor escalation

Non-medical questions go to the receptionist. Medical questions go to the doctor.

```mermaid
flowchart LR
    Q1["Patient sends a query"] --> Q2{"Type of query"}
    Q2 -->|"Booking, bill, clinic info"| Q3["Receptionist answers"]
    Q2 -->|"Medical question"| Q4["Receptionist escalates to doctor"]
    Q4 --> Q5["Doctor replies to patient directly"]
    Q3 --> Q6["Query resolved"]
    Q5 --> Q6
```

> **Note:** This app is not an emergency service. For urgent messages, the patient sees: "In an emergency, call 112 or go to the nearest hospital."

## RBAC: who can do what

RBAC (role-based access control) decides what each role can see and do.
**Clinic Admin** (the clinic owner or manager) is not a separate app. It is extra permission inside the Clinic Panel. A doctor who owns the clinic can also be a Clinic Admin.

| Feature or data | Receptionist | Doctor | Patient | Clinic Admin |
|---|:---:|:---:|:---:|:---:|
| Register a patient | ✅ | ✅ (solo clinic) | ✅ Self | ✅ |
| View patient basic details | ✅ | ✅ | ✅ Own | ✅ |
| View medical history and diagnosis | ❌ | ✅ | ✅ Own | ❌ |
| Write diagnosis and notes | ❌ | ✅ | ❌ | ❌ |
| Create or change prescription | ❌ | ✅ Own patients | ❌ | ❌ |
| View prescription | ❌ | ✅ | ✅ Own | ❌ |
| Book, reschedule or cancel appointment | ✅ | ✅ Own | ✅ Own | ✅ |
| Set doctor availability | ⚠️ If allowed | ✅ Own | ❌ | ✅ |
| Manage queue and check-in | ✅ | ✅ Call next | ❌ | ✅ |
| Generate invoice and record payment | ✅ | ❌ | ❌ | ✅ |
| Cancel or reverse a payment | ❌ | ❌ | ❌ | ✅ |
| View revenue | ❌ | ✅ Own only | ❌ | ✅ Whole clinic |
| Audio, video and chat consultation | ❌ | ✅ | ✅ Own | ❌ |
| Clinical chat with the patient | ❌ | ✅ | ✅ | ❌ |
| Admin chat (booking, bills) | ✅ | ⚠️ If escalated | ✅ | ✅ |
| Upload medical reports | ✅ | ✅ | ✅ Own | ❌ |
| Add or remove staff, clinic settings | ❌ | ❌ | ❌ | ✅ |
| View audit log | ❌ | ❌ | ❌ | ✅ |

✅ Allowed · ❌ Not allowed · ⚠️ Only when permission is given · **Own** = only their own data

**Key rules**

- **Medical data is private:** only doctors and the patient can see medical history, diagnosis and prescriptions. The receptionist cannot.
- **Only the doctor can write prescriptions.** Once issued, a prescription is never edited. Any change creates a new version.
- **Every clinic's data is separate:** Clinic A can never see Clinic B's patients.
- **Every important action is logged:** who viewed or changed medical records, prescriptions and bills.
