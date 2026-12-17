{% for skill in site.data.skills.technical %}
- **{{ skill.name }}** | **Level:** {{ skill.level }}

  {{ skill.details }}

{% endfor %}
