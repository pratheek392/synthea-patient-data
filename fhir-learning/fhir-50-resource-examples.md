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

## 11. BodyStructure

**Definition:** Represents a specific anatomical structure or abnormality in a patient's body.

**Example 1:** A doctor identifies and records a tumor in John's left kidney.

**Example 2:** A dermatologist documents the location and size of a skin lesion on Mary's right arm.

## 12. Bundle

**Definition:** Groups multiple FHIR resources into a single collection for exchanging or processing healthcare information.

**Example 1:** A hospital sends a patient's demographics, diagnoses and medication records together in a single Bundle.

**Example 2:** A FHIR server returns multiple Patient resources in a Bundle when a user searches for patients named John.

## 13. CapabilityStatement

**Definition:** Describes the FHIR resources, operations and functionalities supported by a healthcare system.

**Example 1:** A hospital's FHIR server declares that it supports creating, reading and updating Patient resources.

**Example 2:** A laboratory system declares that it supports searching and retrieving Observation and DiagnosticReport resources.

## 14. CarePlan

**Definition:** Represents a planned set of healthcare activities intended to address a patient's health needs.

**Example 1:** A doctor creates a diabetes management plan for John that includes medication, exercise and regular blood sugar monitoring.

**Example 2:** A physiotherapist creates a rehabilitation plan for Mary following knee replacement surgery.

## 15. CareTeam

**Definition:** Represents the people and organizations involved in providing care to a patient.

**Example 1:** John's diabetes care team includes a primary care physician, an endocrinologist, a nurse and a dietitian.

**Example 2:** Mary's cancer care team includes an oncologist, a surgeon and a radiation therapist.

## 16. CatalogEntry

**Definition:** Represents an entry in a healthcare catalog containing information about available products or services.

**Example 1:** A laboratory adds a complete blood count test to its catalog of available laboratory services.

**Example 2:** A hospital lists an available insulin pump in its medical equipment catalog.

## 17. ChargeItem

**Definition:** Records a healthcare service or product that may generate a charge for a patient.

**Example 1:** A hospital records a $150 charge item for an X-ray performed on John.

**Example 2:** A clinic records a $100 charge item for Mary's consultation with a physician.

## 18. ChargeItemDefinition

**Definition:** Defines pricing rules and billing conditions for healthcare services or products.

**Example 1:** A hospital defines the standard price of an MRI scan as $800.

**Example 2:** A clinic defines a billing rule that applies an additional charge for consultations outside regular working hours.

## 19. Claim

**Definition:** Represents a request submitted to an insurance company for healthcare reimbursement or adjudication.

**Example 1:** A hospital submits a $5,000 insurance claim for John's knee surgery.

**Example 2:** A pharmacy submits a claim to Mary's insurance company for her prescribed diabetes medication.

## 20. ClaimResponse

**Definition:** Represents the insurance company's adjudication response to a submitted healthcare claim.

**Example 1:** An insurance company processes John's $5,000 surgery claim and approves payment of $4,000.

**Example 2:** An insurance company denies Mary's dental claim because the requested service is not covered under her insurance plan.
## 21. ClinicalImpression

**Definition:** Represents a clinical assessment performed by a healthcare professional to understand a patient's health condition.

**Example 1:** A doctor evaluates John's chest pain, reviews his medical history and suspects a cardiac condition.

**Example 2:** A physician assesses Mary's persistent headaches and suspects migraine based on her symptoms.

## 22. CodeSystem

**Definition:** Defines a collection of codes and their meanings used to represent healthcare information.

**Example 1:** A hospital defines internal codes for different laboratory tests, such as blood glucose and cholesterol tests.

**Example 2:** A clinic defines codes for appointment types, such as routine checkups, emergency visits and follow-up visits.

## 23. Communication

**Definition:** Records information communicated between patients, healthcare professionals or healthcare systems.

**Example 1:** A nurse sends John a message informing him that his blood test results are normal.

**Example 2:** A doctor sends Mary instructions regarding her medication and follow-up appointment.

## 24. CommunicationRequest

**Definition:** Represents a request for information to be communicated to a specific person or organization.

**Example 1:** A doctor requests that a nurse contact John to discuss his abnormal laboratory results.

**Example 2:** A clinic requests that an appointment reminder be sent to Mary one day before her scheduled visit.

## 25. CompartmentDefinition

**Definition:** Defines how FHIR resources are associated with a particular resource instance, such as a patient or encounter.

**Example 1:** A healthcare system defines how a patient's Condition, Observation and MedicationRequest resources belong to the Patient compartment.

**Example 2:** A hospital defines how clinical observations and procedures are associated with the Encounter compartment.

## 26. Composition

**Definition:** Defines the structure and organization of clinical information within a healthcare document.

**Example 1:** A hospital prepares John's discharge summary containing his diagnosis, treatment, medications and follow-up instructions.

**Example 2:** A cardiologist prepares a consultation document containing Mary's medical history, clinical findings and treatment recommendations.

## 27. ConceptMap

**Definition:** Defines relationships and mappings between concepts from different coding systems.

**Example 1:** A hospital maps its internal diagnosis codes to corresponding SNOMED CT codes.

**Example 2:** A laboratory maps its internal blood test codes to corresponding LOINC codes to exchange standardized laboratory information.

## 28. Condition

**Definition:** Represents a patient's diagnosis, disease, health problem or clinical condition.

**Example 1:** John is diagnosed with type 2 diabetes, and the diagnosis is recorded in his electronic health record.

**Example 2:** Mary is diagnosed with asthma, and her condition is documented for future treatment and monitoring.

## 29. Consent

**Definition:** Records a patient's permissions, restrictions or decisions regarding healthcare activities or information sharing.

**Example 1:** John provides consent to share his medical records with a cardiologist.

**Example 2:** Mary refuses permission for her identifiable medical information to be used for research purposes.

## 30. Contract

**Definition:** Represents a formal agreement between parties regarding healthcare services, responsibilities or other obligations.

**Example 1:** A hospital establishes an agreement with an insurance company regarding reimbursement rates for medical procedures.

**Example 2:** A healthcare organization establishes an agreement with an external laboratory to provide diagnostic testing services.
## 31. Coverage

**Definition:** Represents a patient's health insurance coverage or other financial arrangements for healthcare expenses.

**Example 1:** John has an active health insurance policy that covers hospital visits, laboratory tests and prescribed medications.

**Example 2:** Mary receives employer-sponsored health insurance that covers her and her dependent children.

## 32. CoverageEligibilityRequest

**Definition:** Represents a request to verify a patient's insurance eligibility, coverage or available benefits.

**Example 1:** Before John's surgery, the hospital sends a request to his insurance company to verify whether his insurance policy is active.

**Example 2:** A clinic requests confirmation from Mary's insurance company to determine whether physiotherapy is covered under her plan.

## 33. CoverageEligibilityResponse

**Definition:** Represents the insurance company's response to a coverage eligibility request.

**Example 1:** John's insurance company confirms that his insurance policy is active and that his surgery is covered.

**Example 2:** Mary's insurance company confirms that her plan covers a maximum of 20 physiotherapy sessions per year.

## 34. DetectedIssue

**Definition:** Represents an actual or potential clinical issue identified during patient care.

**Example 1:** A healthcare system detects a potentially harmful interaction between two medications prescribed to John.

**Example 2:** A prescribing system identifies that Mary has been prescribed penicillin despite having a documented penicillin allergy.

## 35. Device

**Definition:** Represents an individual medical device used in healthcare.

**Example 1:** A hospital records the serial number, manufacturer and model of a pacemaker implanted in John.

**Example 2:** A hospital maintains information about an infusion pump used in its intensive care unit.

## 36. DeviceDefinition

**Definition:** Describes the general specifications and characteristics of a type or model of medical device.

**Example 1:** A manufacturer defines the technical specifications and capabilities of a particular insulin pump model.

**Example 2:** A hospital records the manufacturer, model and technical specifications of a ventilator model.

## 37. DeviceMetric

**Definition:** Represents a measurement, calculation or setting capability of a medical device.

**Example 1:** A patient monitor defines its heart rate measurement capability in beats per minute.

**Example 2:** A ventilator records the calibration status of its airway pressure measurement capability.

## 38. DeviceRequest

**Definition:** Represents a request or order for a medical device to be provided to or used by a patient.

**Example 1:** A doctor orders a wheelchair for John following a spinal injury.

**Example 2:** A physician requests a continuous glucose monitoring device for Mary to help manage her diabetes.

## 39. DeviceUseStatement

**Definition:** Records information about a medical device that a patient is using, has used or intends to use.

**Example 1:** John reports that he uses a hearing aid every day to manage his hearing impairment.

**Example 2:** Mary reports that she uses a CPAP machine every night to manage her sleep apnea.

## 40. DiagnosticReport

**Definition:** Represents the findings and interpretation of diagnostic tests or investigations performed on a patient.

**Example 1:** A laboratory generates John's complete blood count report containing hemoglobin, red blood cell and white blood cell results.
## 41. DocumentManifest

**Definition:** Represents a collection of healthcare documents grouped together for a specific purpose.

**Example 1:** A hospital groups John's discharge summary, laboratory reports and medication records for referral to a specialist.

**Example 2:** A clinic creates a collection of Mary's medical documents to transfer her care to another hospital.

## 42. DocumentReference

**Definition:** Provides a reference to a healthcare document along with information about its type, author and location.

**Example 1:** A hospital creates a reference to John's discharge summary PDF stored in its document management system.

**Example 2:** A clinic creates a reference to Mary's scanned medical report so healthcare professionals can retrieve it when needed.

## 43. EffectEvidenceSynthesis

**Definition:** Represents summarized research evidence about the effects of a healthcare intervention or exposure.

**Example 1:** Researchers summarize findings from multiple clinical studies about the effectiveness of a diabetes medication in reducing blood sugar levels.

**Example 2:** Researchers combine evidence from several studies to determine whether a rehabilitation program reduces hospital readmissions.

## 44. Encounter

**Definition:** Represents an interaction between a patient and healthcare professionals for the purpose of providing healthcare services.

**Example 1:** John visits the emergency department after experiencing severe chest pain.

**Example 2:** Mary visits her primary care physician for an annual health checkup.

## 45. Endpoint

**Definition:** Represents the technical connection details required to exchange healthcare information between systems.

**Example 1:** A hospital publishes its FHIR API address so authorized external applications can retrieve patient information.

**Example 2:** A laboratory provides an electronic endpoint through which hospitals can receive diagnostic test results.

## 46. EnrollmentRequest

**Definition:** Represents a request to enroll a person in a healthcare insurance plan.

**Example 1:** John submits a request to enroll in a new health insurance plan offered by his employer.

**Example 2:** Mary submits an enrollment request to add her newborn child to her existing health insurance plan.

## 47. EnrollmentResponse

**Definition:** Represents the response to a healthcare insurance enrollment request.

**Example 1:** An insurance company approves John's enrollment request and confirms his enrollment.

**Example 2:** An insurance company rejects Mary's enrollment request because required documentation is missing.

## 48. EpisodeOfCare

**Definition:** Represents a period during which a healthcare organization assumes responsibility for managing a patient's care.

**Example 1:** A hospital manages Mary's maternity care throughout her pregnancy, delivery and postpartum period.

**Example 2:** A cancer treatment center manages John's cancer care over six months, including consultations, chemotherapy and follow-up visits.

## 49. EventDefinition

**Definition:** Defines an event or trigger that can initiate a healthcare workflow or activity.

**Example 1:** A hospital defines patient admission as an event that triggers a notification to the assigned care team.

**Example 2:** A laboratory defines the finalization of a diagnostic test result as an event that triggers a notification to the ordering physician.

## 50. Evidence

**Definition:** Represents scientific evidence about healthcare interventions, exposures and outcomes.

**Example 1:** Researchers document scientific evidence comparing the effectiveness of two medications used to treat type 2 diabetes.

**Example 2:** Researchers document evidence about the effectiveness of a vaccine in preventing a particular infectious disease.
