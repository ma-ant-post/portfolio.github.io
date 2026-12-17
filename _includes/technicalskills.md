{% assign skills = site.data.skills.technical | sort: "name" %}

| Skill | Level | Details |
| :--- | :--- | :--- |
{% for skill in skills %}| {{ skill.name }} | {{ skill.level }} | {{ skill.details }} |
{% endfor %}