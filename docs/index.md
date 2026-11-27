---
hide:
  - navigation
---

# Clinic Management App: Product Plan

<p class="hero-meta">Version <strong>v1.5.0</strong> · Status <strong>Planning</strong> · Abhi sirf plan hai, app nahi bana</p>

One system that connects the **3 main users of a clinic**: the **Receptionist**, the **Doctor** and the **Patient**.
It covers the full patient journey in one place: registration → appointment → consultation → prescription → bill → reminders → follow-up.

**For patients, everything happens on WhatsApp. There is no patient app.** Booking, reminders, prescriptions, bills, medicine reminders, follow-ups and the "thank you for visiting" message all go through a **WhatsApp bot**. If a patient needs help, they can ask the bot to connect them to the clinic's receptionist. Patient ko koi app download nahi karna padega.

## How it all connects

```mermaid
flowchart LR
    R["Clinic Panel<br/>Receptionist"] <--> S[("One common system")]
    D["Doctor Panel<br/>Doctor"] <--> S
    S <--> W["WhatsApp Bot"]
    W <--> P["Patient<br/>on WhatsApp"]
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
    - Join link for audio, video or chat consultation
    - "My prescriptions" and "My bills": past records on request
    - Send medical reports as photo or PDF in the chat
    - "Talk to clinic": connects the patient to the receptionist
    - Medical questions go to the doctor through the clinic
    - Rating and feedback after the visit

</div>

> **Change in v1.5.0:** the Patient Panel app is removed. Patients do everything on WhatsApp: booking, reminders, prescriptions, bills, follow-ups, reports and talking to the clinic. The product now has **2 panels** (Clinic and Doctor) plus the **WhatsApp bot** for patients.

## Workflows

Simple flow of how things move between the panels.

### 1. Appointment booking

```mermaid
flowchart LR
    A["Patient books on WhatsApp<br/>or receptionist books"] --> B["Doctor's schedule<br/>updated"] --> C["WhatsApp<br/>confirmation"] --> D["WhatsApp reminder<br/>before visit"]
```

### 2. Clinic visit

```mermaid
flowchart LR
    A["Patient arrives"] --> B["Receptionist<br/>checks in"] --> C["Doctor<br/>consultation"] --> D["Digital<br/>prescription"] --> E["Bill and<br/>payment"] --> F["WhatsApp: thank you,<br/>prescription and bill"]
```

### 3. Online consultation

```mermaid
flowchart LR
    A["Book online<br/>appointment"] --> B["Join link<br/>on WhatsApp"] --> C["Audio, video<br/>or chat with doctor"] --> D["Prescription and bill<br/>on WhatsApp"]
```

### 4. After the visit

```mermaid
flowchart LR
    A["Medicine reminders<br/>on WhatsApp"] --> B["Follow-up reminder<br/>on WhatsApp"] --> C["Patient books<br/>follow-up from chat"] --> D["Feedback<br/>on WhatsApp"]
```

### 5. Talk to clinic

```mermaid
flowchart LR
    A["Patient messages<br/>the bot"] --> B["Taps<br/>Talk to clinic"] --> C["Receptionist<br/>replies"] --> D["Medical question?<br/>Goes to doctor"]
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
