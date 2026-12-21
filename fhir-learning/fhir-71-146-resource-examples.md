# FHIR R4 Resources 71–146 – Definitions and Real-Life Scenarios

## 71. Location

**Definition:** Identifies a physical or virtual place where healthcare activities occur.

**Example 1:** A hospital records Room 205 as the location of a patient's inpatient stay.

**Example 2:** A clinic records its downtown vaccination site and opening hours.

## 72. Measure

**Definition:** Defines how a healthcare quality or performance metric is calculated.

**Example 1:** A quality team defines a measure for the percentage of eligible adults who receive colorectal cancer screening.

**Example 2:** A hospital defines a measure for the proportion of eligible patients who complete medication reconciliation after discharge.

## 73. MeasureReport

**Definition:** Records the calculated results of a healthcare measure for a population or individual.

**Example 1:** A clinic reports that 320 of 400 eligible patients completed a screening during the reporting year.

**Example 2:** A quality analyst records whether an individual patient met the criteria for a preventive care measure.

## 74. Media

**Definition:** Records information about a captured image, video, or audio recording used in healthcare.

**Example 1:** A nurse captures a photograph of a wound and associates it with the patient's record.

**Example 2:** A clinician stores a short video documenting a patient's gait during a rehabilitation assessment.

## 75. Medication

**Definition:** Identifies a medicine, including its form and ingredients when relevant.

**Example 1:** A pharmacy records a tablet containing 500 mg of metformin as a medication product.

**Example 2:** A hospital identifies a particular strength and formulation of an intravenous saline product.

## 76. MedicationAdministration

**Definition:** Records the actual administration of a medication or an administration that did not occur.

**Example 1:** A nurse documents that a prescribed antibiotic was administered at 9 AM.

**Example 2:** A nurse records that a scheduled dose was not given because the patient declined it.

## 77. MedicationDispense

**Definition:** Records a medication being supplied to a patient.

**Example 1:** A pharmacist documents that a patient collected 30 prescribed tablets.

**Example 2:** A hospital pharmacy records that it supplied a labeled medication package to a patient's ward.

## 78. MedicationKnowledge

**Definition:** Describes reusable reference information about a medicine, such as its characteristics or how it is used.

**Example 1:** A pharmacy knowledge base records available strengths and dosage forms of a medication.

**Example 2:** A hospital formulary maintains reference information about a medicine's storage requirements.

## 79. MedicationRequest

**Definition:** Represents an order or request for a medication and instructions for its use.

**Example 1:** A physician enters a prescription for a patient's diabetes medication.

**Example 2:** A hospital doctor orders an antibiotic for an admitted patient.

## 80. MedicationStatement

**Definition:** Records a statement that a patient is taking, has taken, or plans to take a medication.

**Example 1:** During medication reconciliation, a patient reports taking an over-the-counter allergy medicine.

**Example 2:** A clinician records that a patient stopped taking a previously reported medication.

## 81. MedicinalProduct

**Definition:** Describes a medicinal product for regulatory or product registration purposes.

**Example 1:** A manufacturer submits a description of a new tablet product for regulatory review.

**Example 2:** A regulator maintains the approved product name and associated manufacturer information for a vaccine.

## 82. MedicinalProductAuthorization

**Definition:** Records regulatory authorization details for a medicinal product.

**Example 1:** A regulator records the date and identifier of a marketing authorization for a new medicine.

**Example 2:** A pharmaceutical company records a renewal of an existing product authorization in a specific jurisdiction.

## 83. MedicinalProductContraindication

**Definition:** Describes a situation in which a medicinal product should not be used according to product information.

**Example 1:** A regulatory team records that a product is contraindicated in patients with a known hypersensitivity to an ingredient.

**Example 2:** A manufacturer documents a contraindication for a product in a specified patient population according to its approved labeling.

## 84. MedicinalProductIndication

**Definition:** Describes a condition or purpose for which a medicinal product is indicated.

**Example 1:** A regulatory dossier records that a medicine is indicated for a particular type of arthritis.

**Example 2:** A manufacturer records the approved indication of a vaccine for preventing a specified infection.

## 85. MedicinalProductIngredient

**Definition:** Describes an ingredient of a medicinal product, including its role and strength where applicable.

**Example 1:** A manufacturer records the active ingredient and strength of a tablet in its regulatory dossier.

**Example 2:** A product-registration team records an inactive ingredient used to make a capsule shell.

## 86. MedicinalProductInteraction

**Definition:** Describes known interactions involving a medicinal product.

**Example 1:** A regulatory team records a documented interaction between a medicine and another medicinal product.

**Example 2:** A product-information team records an interaction with a food category described in the approved label.

## 87. MedicinalProductManufactured

**Definition:** Describes the manufactured form of a medicinal product before it is presented for administration.

**Example 1:** A manufacturer records a vial containing a freeze-dried medicinal powder as the manufactured item.

**Example 2:** A manufacturer records a coated tablet produced as part of a registered medicinal product.

## 88. MedicinalProductPackaged

**Definition:** Describes how a medicinal product is packaged and presented.

**Example 1:** A registration dossier describes a carton containing three blister packs of ten tablets each.

**Example 2:** A manufacturer describes a package containing a vial and its accompanying diluent.

## 89. MedicinalProductPharmaceutical

**Definition:** Describes the pharmaceutical form of a product as administered and its route of administration.

**Example 1:** A regulatory team describes a powder after reconstitution as a solution intended for intravenous administration.

**Example 2:** A manufacturer describes an oral tablet's administrable dose form and route.

## 90. MedicinalProductUndesirableEffect

**Definition:** Describes unwanted effects associated with a medicinal product in its product information.

**Example 1:** A regulatory team records nausea as a documented adverse reaction in a product label.

**Example 2:** A manufacturer documents the reported frequency category of a rash associated with a medicinal product.

## 91. MessageDefinition

**Definition:** Defines the structure and expectations of a type of FHIR message.

**Example 1:** An integration team specifies which resources must accompany a patient registration message.

**Example 2:** A laboratory defines the required focus resources for a results notification message.

## 92. MessageHeader

**Definition:** Provides routing, event, and processing context for a FHIR message bundle.

**Example 1:** A hospital sends a patient update message with its event type, sender, and destination identified.

**Example 2:** A laboratory sends a results message whose header identifies the receiving system and referenced report.

## 93. MolecularSequence

**Definition:** Represents molecular sequence information, such as a DNA sequence or variant coordinates.

**Example 1:** A genomics laboratory records DNA variant coordinates found in a patient's sequencing test.

**Example 2:** A research team records a reference sequence and observed sequence for a genetic analysis.

## 94. NamingSystem

**Definition:** Documents identifiers or code-system namespaces and their recognized unique identifiers.

**Example 1:** A hospital registers the namespace URI used for its medical record numbers.

**Example 2:** An integration team records the OID and URI that identify a local laboratory coding system.

## 95. NutritionOrder

**Definition:** Represents a request for a patient's diet, oral supplements, or enteral feeding.

**Example 1:** A dietitian enters a hospital diet order for a patient who requires a specified texture.

**Example 2:** A clinician orders an enteral nutrition formula for an inpatient according to the patient's care plan.

## 96. Observation

**Definition:** Represents a measured or observed finding about a patient or other subject.

**Example 1:** A nurse records a patient's heart rate of 75 beats per minute during a checkup.

**Example 2:** A laboratory records a patient's hemoglobin result as an individual measurement.

## 97. ObservationDefinition

**Definition:** Defines the expected characteristics of a type of observation.

**Example 1:** A laboratory specifies the permitted unit and numeric result type for a hemoglobin test.

**Example 2:** A clinical team defines the expected data type and reference ranges for a body temperature measurement.

## 98. OperationDefinition

**Definition:** Describes a FHIR operation and its input and output parameters.

**Example 1:** An API team defines the parameters accepted by a custom patient-matching operation.

**Example 2:** A terminology service documents the inputs and outputs of a code-validation operation.

## 99. OperationOutcome

**Definition:** Reports errors, warnings, or other information about a FHIR operation.

**Example 1:** A server returns a validation issue after receiving a Patient resource without a required identifier.

**Example 2:** A server returns a warning explaining that an optional search parameter was not supported.

## 100. Organization

**Definition:** Represents a formal or informal grouping of people with a common purpose, such as a healthcare institution.

**Example 1:** A FHIR directory records a hospital's name, identifier, and contact information.

**Example 2:** A healthcare network records an independent laboratory as a separate organization.

## 101. OrganizationAffiliation

**Definition:** Describes a relationship between organizations and the services or roles involved.

**Example 1:** A directory records that a laboratory provides testing services for a hospital network.

**Example 2:** A payer directory records that an independent clinic participates in its provider network.

## 102. Parameters

**Definition:** Carries named input or output values for a FHIR operation.

**Example 1:** A client sends a code and code-system URI as named parameters for a terminology validation operation.

**Example 2:** A server returns named parameters containing the result and message of a code-validation operation.

## 103. Patient

**Definition:** Represents demographic and administrative details of an individual receiving healthcare.

**Example 1:** A hospital registers a new patient with a name, date of birth, and medical record number.

**Example 2:** A clinic updates a patient's home address and telephone number after a move.

## 104. PaymentNotice

**Definition:** Notifies another party about a payment made or expected for healthcare services.

**Example 1:** An insurer sends a hospital a notice that payment has been issued for a processed claim.

**Example 2:** A payer notifies a clinic that a previously reported payment was canceled.

## 105. PaymentReconciliation

**Definition:** Provides payment allocation details so a recipient can match payment amounts to claims or invoices.

**Example 1:** An insurer sends a hospital details showing how a single payment is distributed across five claims.

**Example 2:** A billing analyst reconciles an electronic payment with individual claim payment amounts using the payer's reconciliation record.

## 106. Person

**Definition:** Represents demographics and identity links for a person across different healthcare roles or records.

**Example 1:** A health information exchange links two Patient records belonging to the same individual through a Person resource.

**Example 2:** A directory links an individual's Patient and Practitioner records to the same Person identity.

## 107. PlanDefinition

**Definition:** Defines a reusable plan or protocol containing related activities and decision rules.

**Example 1:** A hospital defines a reusable postoperative follow-up workflow with scheduled assessments.

**Example 2:** A clinic creates a preventive screening protocol that specifies which actions apply when eligibility criteria are met.

## 108. Practitioner

**Definition:** Represents an individual involved in providing healthcare or related services.

**Example 1:** A hospital records a physician's name, qualifications, and professional identifier.

**Example 2:** A clinic registers a registered nurse's professional details in its directory.

## 109. PractitionerRole

**Definition:** Describes the services, specialties, and organizational context of a practitioner's role.

**Example 1:** A directory records that Dr. Lee works as a cardiologist at a particular hospital.

**Example 2:** A clinic records that a nurse provides vaccination services at two locations.

## 110. Procedure

**Definition:** Records an action performed on or for a patient or other subject.

**Example 1:** A surgeon documents that a patient's knee replacement was completed on a particular date.

**Example 2:** A clinician records that wound dressing was performed during a follow-up visit.

## 111. Provenance

**Definition:** Records who or what created, revised, or otherwise contributed to a resource and when.

**Example 1:** A system records that a laboratory interface created an Observation from a received result.

**Example 2:** A hospital records which clinician and application updated a patient's demographic resource.

## 112. Questionnaire

**Definition:** Defines a structured form or set of questions for collecting information.

**Example 1:** A clinic creates a reusable registration questionnaire asking for address and emergency contact details.

**Example 2:** A research team defines a standardized patient satisfaction survey with five response choices.

## 113. QuestionnaireResponse

**Definition:** Records answers to a Questionnaire for a particular respondent or subject.

**Example 1:** A patient completes a registration form, and the portal stores the submitted responses.

**Example 2:** A research participant completes a satisfaction survey, and the system records each selected answer.

## 114. RelatedPerson

**Definition:** Describes someone associated with a patient who is not the subject of the patient's care.

**Example 1:** A pediatric clinic records a child's father as a parent and contact person.

**Example 2:** A hospital records an adult patient's daughter as an informal caregiver.

## 115. RequestGroup

**Definition:** Groups related requests and defines how their actions relate to one another.

**Example 1:** A hospital groups orders for preoperative blood tests and an assessment into one coordinated set of requests.

**Example 2:** A clinician groups follow-up laboratory and consultation requests that must be completed in a specified order.

## 116. ResearchDefinition

**Definition:** Defines a research question involving a population and relevant exposures or outcomes.

**Example 1:** A research team specifies a question about whether a rehabilitation program is associated with fewer readmissions in adults.

**Example 2:** A study team defines a research question comparing preventive screening participation across two populations.

## 117. ResearchElementDefinition

**Definition:** Defines a reusable research population, exposure, or outcome for research definitions.

**Example 1:** A research team defines the eligibility characteristics of an adult asthma study population.

**Example 2:** Researchers define a hospital readmission within 30 days as a reusable outcome element.

## 118. ResearchStudy

**Definition:** Describes a research investigation, including its objectives, status, and sponsor.

**Example 1:** A university records a clinical study investigating a new monitoring approach, including its recruitment status.

**Example 2:** A hospital records an observational study comparing follow-up care outcomes.

## 119. ResearchSubject

**Definition:** Records the participation of an individual or other subject in a research study.

**Example 1:** A coordinator records that a consenting participant has enrolled in a clinical study.

**Example 2:** A study team records that a participant withdrew from an observational study.

## 120. RiskAssessment

**Definition:** Records an assessment of the likelihood of future outcomes for a subject.

**Example 1:** A clinician records a patient's estimated fall risk during hospital admission.

**Example 2:** A healthcare system records an estimated risk of readmission based on documented indicators.

## 121. RiskEvidenceSynthesis

**Definition:** Summarizes research evidence about the likelihood of an outcome in a defined population.

**Example 1:** Researchers combine studies to estimate the risk of readmission among a defined group of discharged patients.

**Example 2:** A research team summarizes evidence about the incidence of a specified complication in a study population.

## 122. Schedule

**Definition:** Provides availability information for a healthcare service, practitioner, location, or other schedulable actor.

**Example 1:** A clinic creates a schedule for its cardiology consultations over the next month.

**Example 2:** A hospital publishes an MRI scanner's availability schedule for its scheduling system.

## 123. SearchParameter

**Definition:** Defines a searchable parameter for FHIR resources and how its value is obtained.

**Example 1:** An API team defines a custom search parameter for a Patient extension that stores a registration category.

**Example 2:** A server defines a search parameter that matches Observation resources to a particular specimen identifier.

## 124. ServiceRequest

**Definition:** Represents a request to perform a healthcare service, test, or procedure.

**Example 1:** A doctor orders a complete blood count laboratory test.

**Example 2:** A clinician submits a referral request for physiotherapy services.

## 125. Slot

**Definition:** Represents a specific time interval in a schedule and its booking status.

**Example 1:** A clinic marks a 10 AM to 10:30 AM appointment slot as available.

**Example 2:** A radiology department marks a scheduled scanner time slot as booked.

## 126. Specimen

**Definition:** Represents a sample collected for examination or testing.

**Example 1:** A laboratory records a blood sample with its collection time and accession number.

**Example 2:** A pathology department records a tissue specimen collected during a procedure.

## 127. SpecimenDefinition

**Definition:** Defines the acceptable types and handling requirements of specimens for testing.

**Example 1:** A laboratory defines the required blood collection tube and minimum volume for a test.

**Example 2:** A testing service specifies storage and transport conditions for a particular urine specimen type.

## 128. StructureDefinition

**Definition:** Defines the structure, constraints, or extensions used by FHIR resources and data types.

**Example 1:** A US Core profile specifies additional requirements for the Patient resource.

**Example 2:** An implementation team defines a FHIR extension for an organization-specific registration field.

## 129. StructureMap

**Definition:** Defines transformation rules between structured representations.

**Example 1:** An integration team maps source patient demographic fields into a FHIR Patient resource.

**Example 2:** A data migration team defines rules for transforming legacy laboratory records into FHIR Observation resources.

## 130. Subscription

**Definition:** Requests notifications when matching resource changes occur on a FHIR server.

**Example 1:** A laboratory application subscribes to newly finalized diagnostic reports matching its criteria.

**Example 2:** A healthcare integration service subscribes to updates of Patient resources that satisfy its configured search criteria.

## 131. Substance

**Definition:** Identifies a material or substance and may describe its ingredients or a specific instance.

**Example 1:** A hospital records a cleaning solution as a substance used in its facilities.

**Example 2:** A pharmacy identifies a chemical substance included in a compounded medicinal product.

## 132. SubstanceNucleicAcid

**Definition:** Describes the molecular structure and subunits of a nucleic acid substance for product or regulatory information.

**Example 1:** A manufacturer records the strand and sequence details of an investigational RNA substance in a regulatory dossier.

**Example 2:** A regulatory team documents the number of strands and structural modifications of a DNA-based medicinal substance.

## 133. SubstancePolymer

**Definition:** Describes the structural characteristics of a polymer substance.

**Example 1:** A manufacturer records the repeating units of a polymer used in a medicinal product.

**Example 2:** A regulatory team describes the molecular structure of a polymer excipient in a product dossier.

## 134. SubstanceProtein

**Definition:** Describes the amino acid sequences and subunit characteristics of a protein substance.

**Example 1:** A manufacturer documents the amino acid sequence of a therapeutic protein in a product registration dossier.

**Example 2:** A regulatory team records the subunit characteristics of a protein-based medicinal substance.

## 135. SubstanceReferenceInformation

**Definition:** Records supporting scientific reference information about a substance, including relevant biological or target information.

**Example 1:** A regulatory scientist records published information linking a substance to a biological target.

**Example 2:** A registration team records reference information about a substance's gene-related characteristics.

## 136. SubstanceSourceMaterial

**Definition:** Describes the biological source material from which a substance is derived.

**Example 1:** A manufacturer records the plant species and harvested part used to obtain a medicinal extract.

**Example 2:** A regulatory dossier documents the organism and source material used to produce a biologically derived substance.

## 137. SubstanceSpecification

**Definition:** Provides detailed identification and scientific or regulatory characterization of a substance.

**Example 1:** A registration team records the molecular formula, names, and identifiers of an active pharmaceutical ingredient.

**Example 2:** A manufacturer documents structural and molecular properties of a substance in a regulatory submission.

## 138. SupplyDelivery

**Definition:** Records the delivery of healthcare supplies to their intended destination or receiver.

**Example 1:** A hospital warehouse records the delivery of sterile gloves to the surgical department.

**Example 2:** A clinic records receipt of a shipment of syringes from its distribution center.

## 139. SupplyRequest

**Definition:** Represents a request for healthcare supplies to be provided.

**Example 1:** A hospital department requests 100 sterile dressing packs from the supply warehouse.

**Example 2:** A clinic submits a request for a replacement stock of blood collection tubes.

## 140. Task

**Definition:** Tracks the progress and status of a unit of work that needs to be performed.

**Example 1:** A care coordinator creates a task for a nurse to contact a patient about a referral.

**Example 2:** A laboratory technician updates a task to completed after processing a specimen.

## 141. TerminologyCapabilities

**Definition:** Describes the terminology functions and features supported by a terminology service.

**Example 1:** A server publishes that it supports expanding value sets and validating codes.

**Example 2:** A terminology service describes which coding systems and versions it supports for lookup.

## 142. TestReport

**Definition:** Records the results of running a FHIR test script.

**Example 1:** A QA analyst records that a Patient creation scenario passed and an invalid-input scenario failed.

**Example 2:** An interoperability team records the assertions that passed or failed during a terminology service test.

## 143. TestScript

**Definition:** Defines test cases, operations, and assertions used to verify a FHIR implementation.

**Example 1:** A QA engineer defines a script that creates a Patient resource and checks for HTTP 201.

**Example 2:** A tester defines a script that searches for an Observation and checks that the expected resource is returned.

## 144. ValueSet

**Definition:** Defines a selection of codes from one or more code systems for a particular use.

**Example 1:** An implementation team defines the acceptable administrative gender codes for a patient data field.

**Example 2:** A clinical project defines a value set of codes representing eligible screening procedures.

## 145. VerificationResult

**Definition:** Records the status, source, and details of verification of healthcare information.

**Example 1:** A provider directory records that a physician's license details were verified against a licensing source.

**Example 2:** A directory team records that a clinic's address was confirmed and schedules its next verification.

## 146. VisionPrescription

**Definition:** Represents authorization for a patient to receive glasses or contact lenses.

**Example 1:** An optometrist records a patient's eyeglasses prescription, including the lens powers for each eye.

**Example 2:** An eye care provider records a contact lens prescription with the required lens parameters.

## References

- HL7 FHIR R4 resource index: https://hl7.org/fhir/R4/resourcelist.html
- HL7 FHIR R4 resource-type value set: https://hl7.org/fhir/R4/valueset-resource-types.html

All examples are fictional, written for educational use, and are not medical advice or actual patient records. They illustrate resource purposes rather than complete validated FHIR instances.
