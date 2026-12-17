{% for skill in site.data.skills.soft %}
- **{{ skill.name }}** | **Level:** {{ skill.level }}

  {{ skill.details }}

{% endfor %}
