# FHIR R4 Resources – Definitions and Real-Life Scenarios

## 1. Account

**Definition:** Used to track healthcare charges and financial transactions associated with an account.

**Example 1:** A hospital creates an account for John's knee surgery to track surgery, medication and room charges.

**Example 2:** A clinic maintains an account for Mary's consultation and laboratory expenses.

## 2. ActivityDefinition

**Definition:** Defines a reusable healthcare activity that can be performed when needed.

**Example 1:** A hospital defines a standard activity for collecting blood samples from patients.

**Example 2:** A clinic defines a standard activity for measuring blood pressure during routine checkups.

## 3. AdverseEvent

**Definition:** Records an unwanted or potentially harmful event associated with healthcare.

**Example 1:** A patient develops a severe rash after receiving an antibiotic.

**Example 2:** A patient experiences dizziness and nausea after receiving a vaccine.

## 4. AllergyIntolerance

**Definition:** Records a patient's allergy or intolerance to a particular substance.

**Example 1:** John is allergic to penicillin, so the doctor checks his allergy record before prescribing medication.

**Example 2:** Mary has a peanut allergy, which is documented in her electronic health record.

## 5. Appointment

**Definition:** Represents a scheduled healthcare appointment.

**Example 1:** John schedules an appointment with his cardiologist on Monday at 10 AM.

**Example 2:** Mary books a dental appointment for a routine checkup.

## 6. AppointmentResponse

**Definition:** Records a participant's response to a scheduled appointment.

**Example 1:** John confirms that he will attend his scheduled doctor appointment.

**Example 2:** A doctor declines an appointment because they are unavailable at the requested time.

## 7. AuditEvent

**Definition:** Records system activities for security, monitoring and auditing purposes.

**Example 1:** A hospital records when a nurse accesses John's electronic health record.

**Example 2:** A healthcare system records when an employee exports patient information.

## 8. Basic

**Definition:** Represents information that does not have a suitable dedicated FHIR resource.

**Example 1:** A hospital represents a custom administrative record that is not covered by existing FHIR resources.

**Example 2:** A clinic represents a custom registration checklist using the Basic resource with extensions.

## 9. Binary

**Definition:** Stores raw digital content such as documents, images or other files.

**Example 1:** A hospital stores the contents of a patient's discharge summary PDF.

**Example 2:** A clinic stores the contents of a scanned patient consent form.

## 10. BiologicallyDerivedProduct

**Definition:** Represents a biological product obtained from a human or other biological source for therapeutic use.

**Example 1:** A blood bank records a donated unit of blood intended for transfusion.

**Example 2:** A transplant center records donated tissue intended for transplantation.