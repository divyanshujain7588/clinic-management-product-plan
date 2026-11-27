---
hide:
  - navigation
---

# Clinic Management App: Product Plan

<p class="hero-meta">Version <strong>v1.2.0</strong> · Status <strong>Planning</strong> · Abhi sirf plan hai, app nahi bana</p>

One app that connects the **3 main users of a clinic**: the **Receptionist**, the **Doctor** and the **Patient**.
It covers the full patient journey in one place: registration → appointment → consultation → prescription → bill → reminders → follow-up.

**For patients, WhatsApp is the main channel.** Reminders, prescriptions, bills, medicine reminders, follow-ups and the "thank you for visiting" message all go through a **WhatsApp bot**. If a patient needs help, they can ask the bot to connect them to the clinic's receptionist. Patient ko alag app download karna zaroori nahi hai.

## How it all connects

```mermaid
flowchart LR
    R["Clinic Panel<br/>Receptionist"] <--> S[("One common system")]
    D["Doctor Panel<br/>Doctor"] <--> S
    S <--> W["WhatsApp Bot"]
    W <--> P["Patient<br/>on WhatsApp"]
    S <-.-> A["Patient Panel<br/>optional app"]
    A <-.-> P
```

When something changes in one place (for example, an appointment is booked), everything else updates instantly and the patient gets a WhatsApp message.

## Panels and features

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
    - WhatsApp chat inbox: reply to patients who ask the bot for the clinic `new`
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
    - Digital prescription (auto-sent to the patient on WhatsApp)
    - Coordinate with the receptionist
    - Live queue: call the next patient

-   :material-whatsapp: **3. WhatsApp Bot (for patients)**

    ---

    - Appointment confirmation
    - Appointment reminders
    - "Thank you for visiting" message after the visit
    - Prescription PDF on WhatsApp
    - Bill and invoice on WhatsApp
    - Medicine reminders from the prescription
    - Follow-up reminders, book the follow-up from chat
    - Book, reschedule or cancel appointments from chat
    - "Talk to clinic": connects the patient to the receptionist
    - Rating and feedback after the visit

-   :material-account-heart: **4. Patient Panel (optional app)**

    ---

    - Login with mobile OTP
    - Book, cancel or reschedule appointments
    - Join audio, video or chat consultations
    - Full history of prescriptions and bills
    - Upload medical reports
    - Message the doctor (clinical questions)

</div>

> **Change in v1.2.0:** reminders, prescriptions, bills, follow-ups and the "thank you" message moved from the Patient Panel to WhatsApp. The Patient Panel is now optional, for people who want video calls, full history or report uploads.

## Workflows

Yeh dikhata hai ki features ek panel se doosre panel tak kaise flow karte hain.

### 1. Complete patient journey

The full journey from start to finish, and who handles each step.

```mermaid
flowchart TD
    subgraph W["WhatsApp Bot"]
        A1["Patient books on WhatsApp"]
        A2["Confirmation and reminder"]
        A8["Thank you message, prescription and bill"]
        A9["Medicine reminders"]
        A10["Follow-up reminder"]
        A11["Rating and feedback"]
    end
    subgraph CP["Clinic Panel"]
        B1["Receptionist books for walk-in or phone patient"]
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
    A1 --> C1
    B1 --> C1
    C1 --> A2 --> B3 --> C4 --> C5 --> C6 --> C7 --> B8
    B8 --> A8 --> A9
    A8 --> A11
    C7 --> C8 --> A10 --> B9
```

### 2. Appointment booking

The patient books on WhatsApp (or the app), or the receptionist books it for them.

```mermaid
sequenceDiagram
    participant P as Patient on WhatsApp
    participant W as WhatsApp Bot
    participant R as Clinic Panel
    participant S as System
    participant D as Doctor Panel
    alt Patient books it
        P->>W: Hi, I want an appointment
        W->>P: Shows doctors and free slots
        P->>W: Picks a slot
        W->>S: Book the slot
    else Receptionist books it
        R->>S: Search patient and pick a free slot
    end
    S->>S: Lock the slot so it cannot be double booked
    S-->>D: Appointment added to doctor schedule
    S-->>R: Appointment shows on dashboard
    S-->>W: Send confirmation
    W-->>P: Booking confirmed with date and time
    Note over W,P: Reminder sent on WhatsApp before the appointment
```

### 3. Clinic visit: check-in to "thank you"

```mermaid
sequenceDiagram
    participant P as Patient on WhatsApp
    participant R as Clinic Panel
    participant D as Doctor Panel
    participant W as WhatsApp Bot
    P->>R: Arrives at the clinic
    R->>R: Check-in and add to queue
    R-->>D: Patient arrived and waiting
    D->>D: Call next patient from queue
    D->>D: Consultation, diagnosis and notes
    D->>D: Issue digital prescription
    D-->>R: Consultation completed
    R->>R: Generate invoice and record payment
    W-->>P: Thank you for visiting
    W-->>P: Prescription PDF and bill
    Note over W,P: Medicine reminders start on WhatsApp
```

### 4. Online consultation: audio, video or chat

```mermaid
sequenceDiagram
    participant P as Patient
    participant W as WhatsApp Bot
    participant S as System
    participant D as Doctor Panel
    P->>W: Book an online appointment
    W-->>P: Reminder with join link
    D->>S: Start consultation at the scheduled time
    W-->>P: Doctor is ready, tap the link to join
    P->>D: Audio, video or chat consultation
    alt Connection fails
        W-->>P: Retry, switch to audio, or reschedule free
    end
    D->>S: Diagnosis and digital prescription
    W-->>P: Prescription and bill on WhatsApp
```

### 5. Medicine reminders

```mermaid
flowchart LR
    M1["Doctor issues prescription<br/>e.g. Paracetamol 2 times a day for 5 days"] --> M2["System creates the reminder schedule"]
    M2 --> M3["WhatsApp reminder at each dose time"]
    M3 --> M4{"Prescription changed?"}
    M4 -->|"Yes"| M5["Old reminders stop, new ones start"]
    M4 -->|"No"| M6["Reminders end when the course ends"]
    M3 --> M7["Patient replies STOP to turn off"]
```

### 6. Follow-up

```mermaid
flowchart LR
    F1["Doctor recommends follow-up<br/>e.g. after 7 days"] --> F2["WhatsApp follow-up reminder"]
    F2 --> F3{"Who books it?"}
    F3 -->|"Patient"| F4["Taps Book in WhatsApp chat"]
    F3 -->|"Receptionist"| F5["Books from Clinic Panel"]
    F4 --> F6["Added to doctor schedule"]
    F5 --> F6
    F6 --> F7["WhatsApp confirmation"]
```

### 7. Talk to clinic: bot to receptionist

The bot handles simple things itself. If the patient wants a person, the chat goes to the receptionist.

```mermaid
sequenceDiagram
    participant P as Patient on WhatsApp
    participant W as WhatsApp Bot
    participant R as Clinic Panel
    participant D as Doctor Panel
    P->>W: Message
    W->>P: Menu - Book, My appointments, Prescription, Bill, Talk to clinic
    P->>W: Talk to clinic
    W->>R: Chat handed over to receptionist inbox
    R->>P: Receptionist replies on WhatsApp
    alt Medical question
        R->>D: Escalate to doctor
        D->>P: Doctor replies
    end
    R->>W: Mark chat resolved, bot takes over again
    Note over W,R: Outside clinic hours the bot says when the clinic will reply
```

> **Note:** This app is not an emergency service. The bot never gives medical advice. For urgent messages it replies: "In an emergency, call 112 or go to the nearest hospital."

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
| Reply to patient WhatsApp chats | ✅ | ⚠️ If escalated | - | ✅ |
| Change WhatsApp message templates | ❌ | ❌ | ❌ | ✅ |
| Get prescription and bill on WhatsApp | ❌ | ❌ | ✅ Own | ❌ |
| Upload medical reports | ✅ | ✅ | ✅ Own | ❌ |
| Add or remove staff, clinic settings | ❌ | ❌ | ❌ | ✅ |
| View audit log | ❌ | ❌ | ❌ | ✅ |

✅ Allowed · ❌ Not allowed · ⚠️ Only when permission is given · **Own** = only their own data

**Key rules**

- **Medical data is private:** only doctors and the patient can see medical history, diagnosis and prescriptions. The receptionist cannot, even inside the WhatsApp inbox. Prescription PDFs are sent by the system, not typed by staff.
- **Only the doctor can write prescriptions.** Once issued, a prescription is never edited. Any change creates a new version and updates the medicine reminders.
- **WhatsApp needs patient consent:** the patient agrees (opt-in) to receive messages, and can reply STOP anytime. Prescriptions and bills go only to the patient's registered number.
- **Every clinic's data is separate:** Clinic A can never see Clinic B's patients.
- **Every important action is logged:** who viewed or changed medical records, prescriptions and bills.

> **To verify before launch:** WhatsApp Business API approval, message template approval, and the rules for sending medical documents over WhatsApp in India.
