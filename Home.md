<!-- epic-python documentation master file, created by
sphinx-quickstart on Wed Jan 29 16:16:57 2025.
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

**create_patient**
.. automethod:: create_patient

---

**find_practitioners**
.. automethod:: find_practitioners

---

**find_appointments**
.. automethod:: find_appointments

---

**book_appoinment**
.. automethod:: book_appointment
