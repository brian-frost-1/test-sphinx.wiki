<!-- epic-python documentation master file, created by
sphinx-quickstart on Mon Feb  3 11:56:44 2025.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# epic-python documentation

Add your content using `reStructuredText` syntax. See the
[reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html)
documentation for details.

<a id="module-EpicFramework"></a>

### *exception* EpicFramework.APIError(message)

Bases: `Exception`

### *class* EpicFramework.EpicFramework(private_key, client_id, api_url, token_url)

Bases: `object`

#### book_appointment(patient_id: str, appointment_id: str, note: str | None = None)

Books an appointment in the target system.

Uses patient.id and appointment.id from the create_patient and find_appointments steps.

#### create_patient(first_name: str, last_name: str, birth_date: date, gender: str, ssn: str, email: str | None = None, phone_number: str | None = None, address: Address | None = None) → EpicPatient

Creates a Patient in the target system with the given parameters.

Returns an EpicPatient object referencing the created patient.

#### find_appointments(start: datetime | None = None, end: datetime | None = None, patient_epic_data: dict | None = None) → list[EpicAppointment]

Find available appointments in the given datetime range.

If no datetime range is specified, finds the first available appointments. If only start is specified,
finds the first available appointments from then. If only end is specified, finds the first available
appointments up until then.

Returns up to the first 10 available appointments as EpicAppointment objects.

TODO add number_appointments param. Use “next” pointer to get more appointments

#### find_practitioners(name=None, identifier=None) → list[EpicPractitioner]

Find a practitioner or set of practitioners by name and identifier (such as NPI).

Name can match a portion of (or entirety of) either Family or Given (or both).

#### handle_error(error_response: Response)

Handle 4xx and 5xx errors from Epic API requests.

TODO split between 4xx and 5xx
TODO loop over issues and construct larger error message
