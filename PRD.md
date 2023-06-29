# Introduction
A hospital blood bank fulfills blood product orders made by physicians for patients. This includes products like red blood cells, platelets and plasma. Among other processes, the blood bank will procure the blood product that is most compatible with the patient. For example, if a patient’s blood type is B Negative, the blood bank will try to give them B Negative blood products.

A subset of patients have Human Leukocyte Antigens (HLA) in their blood. Platelet products for these patients must be ordered from a third party supplier, and must be ordered specifically for each HLA patient. The cost for these products is high, and they have an expiration period of only a few days, so the inventory and ordering must be carefully managed.

Blood tank technologists and attending staff review HLA patients’ future platelet order and patient history, decide on a schedule for ordering products from the supplier, and finally place the order with the supplier. This process is currently completely manual and done over email.

# Objective
Introduce an application which would gather many of the above activities into one user interface, with automatic progression between each step in the process.

* Blood bank technologists review the list of patients along with several factors, and set or adjust the HLA product ordering schedule as needed. The following items are reviewed for each patient:
  *  Recent platelet infusions
    * CCI (Corrected Count Increment) - this is a calculation made for each past infusion, based on:
      * Number of platelets infused
      * Pre- and post-infusion platelet count lab test
      * Patient’s body surface area measurement (BSA)
      * Whether or not the product infused was HLA-cross matched, or “random” (i.e. non-HLA)
    * List of upcoming platelet product orders for the patient by physicians
    * Inventory of HLA-cross matched products for the patient that are already in the blood bank
    *  The patient’s HLA testing PDF report
* Blood bank attending staff (medical doctors that work for the blood bank) review the schedules and adjust as necessary
* After attending review, a blood bank technologist will prepare the platelet orders email to be sent to the third party supplier.
* The blood bank attending staff can review the orders email and then send if approved.

# Scope
* User Management
* Notifications
* Ordering schedule management
* Review and approvals
* Pre-existing patient medical info database

# User Personas

 * Blood Bank Technologist: The technologist is our main user and will access the system to do detailed reviews for each patient. Their goal is to produce the ordering schedule for each patient, and to produce the draft ordering email.
 * Blood Bank Attending Physician: This user will review all the data entered by the BBT and approve it or not.

# Functional Requirements 
### Blood Bank Technologist

 * Logs in to the system
 * Can access the list of the patients 
 * Can access the patient details like:
    * Patient infusion history including CCI
    * HLA testing result
    * Existing orders
    * Products in inventory for patient
    * Current schedule with products ordered but not yet received and the frequency of this order
 * Can update the current schedule for the patient meaning the number of products ordered and the frequency that this order will be  * received
 * Waits for an approval from the Blood Bank Attending Physician for the updated data and if the BBAP send a NOT APPROVAL response the BBT needs to review and update again all the data 
 * Generates the supplier order email
 * Waits for approval from the BBAP 
 * Sends the email to the supplier 

### Blood Bank Attending Physician
 * Logs in to the system 
 * Can access the list of the patients 
 * Can access the patient details like:
   * Patient infusion history including CCI
   * HLA testing result
   * Existing orders
   * Products in inventory for patient
   * Current schedule with products ordered but not yet received and the frequency of this order
 * Can send a notification for APPROVAL or NOT of the data updated by the BBT
 * Can also himself update the data and send a notification to the BBT to immediately generate the supplier order email
 * Can send a notification for APPROVAL or NOT of the email compiled by the BBT

# Non-Functional Requirements:
 * The API should be secure and protect against common web attacks
 * The API should have a 99.99% uptime
 * The API should be able to handle at least 100 requests per second
 * The API should have a response time of less than 500ms
 * The API should support JSON requests and responses

# Success Criteria:

* Measured decrease in staff time spent on HLA ordering
* Improved accuracy in orders, resulting in reduced waste
* Improved productivity - reduced number of applications needed for this task

# Testing

* The API will be tested using automated unit tests and integration tests
* The API will be tested for security vulnerabilities
* The API will be tested for performance and scalability
* The API will be tested for usability and user experience

# Milestones

* Finalize external data API
* Finalize application API
* Implement key features (scheduling, order emails)
* Dockerize and deploy to AWS
* User interface streamlining and optimization

# ERD

* Existing Database 
![existingDB](https://github.com/amigoscode/cohort-2-e/assets/120387890/9d59d4ad-9bff-4e06-89da-7d211c95bd98)

* Application Database
![internalDB](https://github.com/amigoscode/cohort-2-e/assets/120387890/159bba38-d19d-424d-be15-c29e9c34fa47)

# API Design

## Users API
* Users list
 <br />GET api/v1/users
* Patient details
 <br />GET api/v1/users/{userId}
* Create user
 <br />POST api/v1/users
* Update user
 <br />PUT api/v1/users/{userId}
* Delete user
 <br />DELETE api/v1/users/{userId}

## Patients API
* Patients list
 <br />GET api/v1/patients
* Patient details
 <br />GET api/v1/patients/{patientId}

## Schedules API
* List of schedules for patients
 <br />GET api/v1/schedules
* Schedule details
 <br />GET api/v1/schedules/{scheduleId}
* Create schedule
 <br />POST api/v1/schedules
* Update schedule
 <br />PUT api/v1/schedules/{scheduleId}
* Update schedule
 <br />PATCH api/v1/schedules/{scheduleId}

## Schedule Versions API
* Schedule versions list
 <br />GET api/v1/schedules/{scheduleId}/versions
* Schedule version
 <br />GET api/v1/schedules/{scheduleId}/versions/{versionId}

## Orders API
* Orders list
 <br />GET api/v1/orders
* Order details
 <br />GET api/v1/orders/{orderId}
* Orders list
 <br />GET api/v1/schedules/{scheduleId}/orders

## Email API
* Emails list
 <br />GET api/v1/emails
* Emails details
 <br />GET api/v1/emails/{emailId}
* Email methods
 <br />POST api/v1/emails/{emailId}/methods

## Providers API
* Provider list
 <br />GET api/v1/providers
* Providers details
 <br />GET api/v1/providers/{providerId}
* Create provider
 <br />POST api/v1/providers
* Update provider
 <br />PUT api/v1/providers/{providerId}






