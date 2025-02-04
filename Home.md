<!-- my-test documentation master file, created by
sphinx-quickstart on Thu Jan 30 17:05:29 2025.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# epic-python Module Reference

### *class* epic_python.EpicFramework(private_key, client_id, api_url, token_url)

EpicFramework class for interacting with the Epic FHIR API.

Provides methods for authentication, patient creation, practitioner search,
appointment search, and appointment booking.

* **Parameters:**
  * **private_key** (*str*) – Private key for signing JWT authentication requests.
  * **client_id** (*str*) – Client ID for API authentication.
  * **api_url** (*str*) – Base URL for the Epic API.
  * **token_url** (*str*) – URL to obtain an authentication token.

---

<a id="create-patient"></a>

## create_patient()

#### create_patient(first_name: str, last_name: str, birth_date: date, gender: str, ssn: str, email: str | None = None, phone_number: str | None = None, address: Address | None = None) → EpicPatient

Creates a new patient in the Epic system.

* **Parameters:**
  * **first_name** (*str*) – The patient’s first name.
  * **last_name** (*str*) – The patient’s last name.
  * **birth_date** (*date*) – The patient’s date of birth.
  * **gender** (*str*) – The patient’s gender.
  * **ssn** (*str*) – The patient’s social security number.
  * **email** (*str* *,* *optional*) – The patient’s email address.
  * **phone_number** (*str* *,* *optional*) – The patient’s phone number.
  * **address** (*Address* *,* *optional*) – The patient’s address.
* **Returns:**
  The newly created patient.
* **Return type:**
  EpicPatient

---

<a id="find-practitioners"></a>

## find_practitioners()

#### find_practitioners(name: str | None = None, identifier: str | None = None) → List[EpicPractitioner]

Search for practitioners based on name or identifier.

* **Parameters:**
  * **name** (*str* *,* *optional*) – Name (partial or full) of the practitioner.
  * **identifier** (*str* *,* *optional*) – Practitioner identifier (e.g., NPI).
* **Returns:**
  A list of matching practitioners.
* **Return type:**
  list of EpicPractitioner

---

<a id="find-appointments"></a>

## find_appointments()

#### find_appointments(start: datetime | None = None, end: datetime | None = None, patient_epic_data: Dict | None = None) → List[EpicAppointment]

Find available appointments in the given datetime range.

- If no datetime range is specified, finds the **first available appointments**.
- If only start is specified, finds the **first available appointments from that time**.
- If only end is specified, finds the **first available appointments up until that time**.

This function returns **up to the first 10 available appointments** as EpicAppointment objects.

TODO Add number_appointments param to allow fetching more than 10 results using “next” pointer

* **Parameters:**
  * **start** (*datetime* *,* *optional*) – The start of the search range.
  * **end** (*datetime* *,* *optional*) – The end of the search range.
  * **patient_epic_data** (*dict* *,* *optional*) – The patient’s Epic data for filtering results.
* **Returns:**
  A list of EpicAppointment objects representing the available appointments.
* **Return type:**
  List[EpicAppointment]
* **Raises:**
  **APIError** – If the request to the Epic API fails.

---

<a id="book-appointment"></a>

## book_appointment()

#### book_appointment(patient_id: str, appointment_id: str, note: str | None = None) → Dict[str, str]

Book an appointment in the target system.

Uses patient_id and appointment_id from the create_patient and find_appointments steps.

* **Parameters:**
  * **patient_id** (*str*) – The ID of the patient booking the appointment.
  * **appointment_id** (*str*) – The ID of the appointment to be booked.
  * **note** (*str* *,* *optional*) – An optional note to be included with the booking.
* **Returns:**
  A dictionary containing the success status and a message.
* **Return type:**
  Dict[str, str]
* **Raises:**
  **APIError** – If the request to the Epic API fails.
