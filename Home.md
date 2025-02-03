<!-- my-test documentation master file, created by
sphinx-quickstart on Thu Jan 30 17:05:29 2025.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Module Reference

EpicFramework Module

This module provides an interface for interacting with the Epic FHIR API.
It allows users to manage patients, practitioners, and appointments within
an Epic system.

Classes:
: APIError: Custom exception for API errors.
  EpicFramework: Main class for handling Epic API requests.

### *exception* my_package.my_package.APIError(message)

Bases: `Exception`

Custom exception class for handling API errors.

* **Parameters:**
  **message** (*str*) – Description of the error.

### *class* my_package.my_package.EpicFramework(private_key, client_id, api_url, token_url)

Bases: `object`

EpicFramework class for interacting with the Epic FHIR API.

Provides methods for authentication, patient creation, practitioner search,
appointment search, and appointment booking.

* **Parameters:**
  * **private_key** (*str*) – Private key for signing JWT authentication requests.
  * **client_id** (*str*) – Client ID for API authentication.
  * **api_url** (*str*) – Base URL for the Epic API.
  * **token_url** (*str*) – URL to obtain an authentication token.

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

#### find_practitioners(name: str | None = None, identifier: str | None = None) → list[epic_python.schemas.EpicPractitioner]

Search for practitioners based on name or identifier.

* **Parameters:**
  * **name** (*str* *,* *optional*) – Name (partial or full) of the practitioner.
  * **identifier** (*str* *,* *optional*) – Practitioner identifier (e.g., NPI).
* **Returns:**
  A list of matching practitioners.
* **Return type:**
  list of EpicPractitioner

#### handle_error(error_response: Response)

Handle 4xx and 5xx errors from Epic API requests.

* **Parameters:**
  **error_response** (*requests.Response*) – The response object from a failed request.
* **Raises:**
  [**APIError**](#my_package.my_package.APIError) – Raised when an API error occurs.
