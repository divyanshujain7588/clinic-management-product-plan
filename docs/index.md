---
hide:
  - navigation
  - toc
---

# Clinic Management App: Product Plan

<p class="hero-meta">Version <strong>v1.0.0</strong> · Status <strong>Planning</strong> · Abhi sirf plan hai, app nahi bana</p>

Ek app jisme clinic ke **3 log** ek saath connected rahenge: **Receptionist**, **Doctor** aur **Patient**.
Patient ka pura safar ek hi jagah: registration → appointment → consultation → prescription → bill → reminder → follow-up.
Clinic mein aake bhi dikha sakte hain, aur ghar se audio, video ya chat par bhi.

## 3 Panel kaise jude hain

```mermaid
flowchart LR
    R["Clinic Panel<br/>Receptionist"] <--> S[("Ek common system")]
    D["Doctor Panel<br/>Doctor"] <--> S
    P["Patient Panel<br/>Patient"] <--> S
```

Ek panel mein kuch bhi change ho (jaise appointment book hui), toh baaki dono panels mein turant update ho jayega.

## 3 Panel aur unke features

<div class="grid cards" markdown>

-   :material-desk: **1. Clinic Panel (Receptionist)**

    ---

    - Dashboard: aaj ke appointments, kaun aa gaya, pending bills
    - Naya patient register karna
    - Purana patient search karna (mobile, naam, ID se)
    - Appointment book karna (doctor ka calendar dekh ke)
    - Appointment reschedule ya cancel karna
    - Billing aur invoice banana
    - Follow-up appointment book karna
    - Appointment reminders (system khud bhejega)
    - Patient ke sawal (queries) handle karna
    - Doctor ke saath coordination
    - Queue management: kaun pehle, kaun baad mein

-   :material-stethoscope: **2. Doctor Panel (Doctor)**

    ---

    - Dashboard: aaj ka overview
    - Apni availability set karna (timing, break, chhutti)
    - Appointments manage karna
    - Naye aur purane patients dekhna
    - Patient ki medical history
    - Diagnosis likhna
    - Revenue aur collection dashboard
    - Audio consultation
    - Video consultation
    - Chat consultation
    - Digital prescription
    - Receptionist ke saath coordination
    - Live queue: agla patient bulana

-   :material-account-heart: **3. Patient Panel (Patient)**

    ---

    - Login aur registration (mobile OTP se) `naya`
    - Khud appointment book karna `naya`
    - Appointment cancel ya reschedule karna `naya`
    - Audio, video ya chat consultation join karna `naya`
    - Prescription dekhna aur download karna `naya`
    - Reports upload karna `naya`
    - Bills aur payment history `naya`
    - Medicine reminders
    - Follow-up reminders
    - Doctor se baat karna
    - Receptionist se baat karna
    - Rating aur feedback

</div>

> `naya` = founder ki list mein nahi tha. Patient panel adhoora tha, isliye ye zaroori features add kiye hain.
