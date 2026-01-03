# System Design

- Loom Link:https://www.loom.com/share/2c88f55341354e2092c5361f0ecb6cb3

- UML Diagram:https://lucid.app/lucidspark/48fccc8f-9162-48f2-a026-27c64539c6d3/edit?viewport_loc=-2275%2C-1083%2C1739%2C1817%2C0_0&invitationId=inv_5b88c39a-bc44-46e8-b0e4-a1b4d5dac155

## Notes:

Feel free to add any notes or planning here.

1. Doctor
   Represents a medical doctor who offers appointment slots.
   Properties

   doctorId
   name
   specialty
   availableSlots (list of time slots)
   appointments (list of Appointment objects)

   **Methods**
   addAvailableSlot(timeSlot)

   removeAvailableSlot(timeSlot)
   viewAppointments()
   updateAppointmentStatus(appointment, status)
   Responsibilities
   Manage available appointment slots
   View and manage their scheduled appointments

2. Patient
   Represents a person who can book appointments.
   Properties
   patientId
   name
   contactInfo
   appointments (list of Appointment objects)

   Methods
   bookAppointment(doctor, timeSlot)
   cancelAppointment(appointment)
   viewAppointments()
   Responsibilities
   Book appointments with doctors
   View and cancel their appointments

3. Appointment
   Represents a scheduled meeting between a doctor and a patient.
   Properties

   appointmentId
   dateTime
   status
   (scheduled, checked-in, in-progress, completed, cancelled)
   doctor
   patient

   **Methods**
   updateStatus(newStatus)
   getDetails()
   Responsibilities
   Store appointment details
   Track and update appointment status
   Relationships Between Classes
   Doctor ↔ Appointment
   One doctor can have many appointments
   Each appointment is associated with one doctor
   (One-to-many relationship)
   Patient ↔ Appointment
   One patient can have many appointments
   Each appointment is associated with one patient
   (One-to-many relationship)
   Doctor ↔ Patient
   No direct relationship
   They are connected through Appointment
   Relationship Summary (Text Diagram)
   Doctor 1 ──── _ Appointment _ ──── 1 Patient
   Status Flow for Appointment
   Scheduled → Checked In → In Progress → Completed
   ↓
   Cancelled
