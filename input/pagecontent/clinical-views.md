{% if site.data.fhir.csp %}
The [WEST-A clinical views](https://vadimperetok.in/west-a-triage-ig/clinical-views.html) show the data that WEST-A triage exchanges for clinicians: an overview, a data table, a mind map and a form preview of each profile.

{% for sd in site.data.structuredefinitions %}{% if sd[1].kind == 'resource' %}- {: #{{sd[0]}}}[{{sd[1].title}}](https://vadimperetok.in/west-a-triage-ig/clinical-views.html#{{sd[0]}})
{% endif %}{% endfor %}
{% else %}
{% include clinical-views.html %}
{% endif %}
