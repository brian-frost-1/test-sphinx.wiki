<div class="body" role="main">

<div id="welcome-to-epic-python-s-documentation" class="section">

# Welcome to epic-python’s Documentation\!<a href="#welcome-to-epic-python-s-documentation" class="headerlink"
title="Link to this heading">¶</a>

</div>

<div id="module-epic_python" class="section">

<span id="api-reference"></span>

# API Reference<a href="#module-epic_python" class="headerlink"
title="Link to this heading">¶</a>

*<span class="pre">class</span><span class="w"> </span>*<span class="sig-prename descclassname"><span class="pre">epic_python.</span></span><span class="sig-name descname"><span class="pre">EpicFramework</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">private_key</span></span>*, *<span class="n"><span class="pre">client_id</span></span>*, *<span class="n"><span class="pre">api_url</span></span>*, *<span class="n"><span class="pre">token_url</span></span>*<span class="sig-paren">)</span><a href="#epic_python.EpicFramework" class="headerlink"
title="Link to this definition">¶</a>  
Bases: <span class="pre">`object`</span>

<span class="sig-name descname"><span class="pre">book_appointment</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">patient_id</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">appointment_id</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">note</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*<span class="sig-paren">)</span><a href="#epic_python.EpicFramework.book_appointment" class="headerlink"
title="Link to this definition">¶</a>  
Books an appointment in the target system.

Uses patient.id and appointment.id from the create_patient and
find_appointments steps.

<span class="sig-name descname"><span class="pre">create_patient</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">first_name</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">last_name</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">birth_date</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">date</span></span>*, *<span class="n"><span class="pre">gender</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">ssn</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span></span>*, *<span class="n"><span class="pre">email</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*, *<span class="n"><span class="pre">phone_number</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">str</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*, *<span class="n"><span class="pre">address</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">Address</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*<span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">→</span> <span class="sig-return-typehint"><span class="pre">EpicPatient</span></span></span><a href="#epic_python.EpicFramework.create_patient" class="headerlink"
title="Link to this definition">¶</a>  
Creates a Patient in the target system with the given parameters.

Returns an EpicPatient object referencing the created patient.

<span class="sig-name descname"><span class="pre">find_appointments</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">start</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">datetime</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*, *<span class="n"><span class="pre">end</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">datetime</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*, *<span class="n"><span class="pre">patient_epic_data</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">dict</span><span class="w"> </span><span class="p"><span class="pre">\|</span></span><span class="w"> </span><span class="pre">None</span></span><span class="w"> </span><span class="o"><span class="pre">=</span></span><span class="w"> </span><span class="default_value"><span class="pre">None</span></span>*<span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">→</span> <span class="sig-return-typehint"><span class="pre">list</span><span class="p"><span class="pre">\[</span></span><span class="pre">EpicAppointment</span><span class="p"><span class="pre">\]</span></span></span></span><a href="#epic_python.EpicFramework.find_appointments"
class="headerlink" title="Link to this definition">¶</a>  
Find available appointments in the given datetime range.

If no datetime range is specified, finds the first available
appointments. If only start is specified, finds the first available
appointments from then. If only end is specified, finds the first
available appointments up until then.

Returns up to the first 10 available appointments as EpicAppointment
objects.

TODO add number_appointments param. Use “next” pointer to get more
appointments

<span class="sig-name descname"><span class="pre">find_practitioners</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">name</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span>*, *<span class="n"><span class="pre">identifier</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span>*<span class="sig-paren">)</span> <span class="sig-return"><span class="sig-return-icon">→</span> <span class="sig-return-typehint"><span class="pre">list</span><span class="p"><span class="pre">\[</span></span><span class="pre">EpicPractitioner</span><span class="p"><span class="pre">\]</span></span></span></span><a href="#epic_python.EpicFramework.find_practitioners"
class="headerlink" title="Link to this definition">¶</a>  
Find a practitioner or set of practitioners by name and identifier (such
as NPI).

Name can match a portion of (or entirety of) either Family or Given (or
both).

<span class="sig-name descname"><span class="pre">handle_error</span></span><span class="sig-paren">(</span>*<span class="n"><span class="pre">error_response</span></span><span class="p"><span class="pre">:</span></span><span class="w"> </span><span class="n"><span class="pre">Response</span></span>*<span class="sig-paren">)</span><a href="#epic_python.EpicFramework.handle_error" class="headerlink"
title="Link to this definition">¶</a>  
Handle 4xx and 5xx errors from Epic API requests.

TODO split between 4xx and 5xx TODO loop over issues and construct
larger error message

</div>

<div id="changelog" class="section">

# Changelog<a href="#changelog" class="headerlink"
title="Link to this heading">¶</a>

See what’s new in each release.

</div>

</div>
