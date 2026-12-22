# Med-EG

A healthcare platform that connects patients, doctors and clinic assistants. A team project.

**Status:** first version built in 2024. A revamp and full restructure is coming, so expect this to change.

![Med-EG doctor portal sign-in](assets/doctor-portal.jpg)

## Product

- **Patients:** book and manage clinic visits, keep their medical history, get medicine reminders.
- **Doctors:** set working days and hours, manage assistants, read and update patient records.
- **Assistants:** manage appointments for a doctor.
- Chat between patients and doctors, and patient record lookup by face recognition.

## My role

Built the doctor web app and the API together with teammates.

## Engineering

```mermaid
flowchart LR
  P[Patient and doctor app<br>Flutter] --> API[REST API<br>Laravel]
  D[Doctor web app<br>React] --> API
  API --> DB[(Database)]
```

**Three roles, one record.** Patients, doctors and assistants each get their own flows over the same medical history: diseases, medicines, allergies, operations and family history.

**Stack:** Laravel · React · Vite · Tailwind CSS · Flutter

## Code

[API](https://github.com/Med-EG/Back_End) · [Doctor web app](https://github.com/Med-EG/front-end-doctor) · [Mobile app](https://github.com/Med-EG/Flutter)
