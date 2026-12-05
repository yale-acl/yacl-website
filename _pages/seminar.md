---
title: Seminar
subtitle: Weekly cryptography and security talks — Fridays 10:30am-11:30am ET in Arthur K Watson 200
---

<p>To be notified about future talks, register to our <a href="{{ site.mailing_list }}" target="_blank" rel="noopener">mailing list</a> and <a href="{{ site.calendar_embed }}" target="_blank" rel="noopener">calendar</a>.
To view past talks, check our <a href="{{ site.youtube_archive }}" target="_blank" rel="noopener">YouTube</a>. Interested in giving a talk? Reach out!</p>

<p>Our theme for this year is the intersection of cryptography and AI. We hope to discuss the risks and opportunities that AI poses to cryptography, alongside how cryptography can be used to enhance privacy and integrity in AI systems. Many talks also span other areas of cryptography, blockchains, systems security, and more.</p>

<h2>Upcoming Talks</h2>
<div class="seminar-full-list">
  {% for talk in site.data.seminars.upcoming %}
    {% include seminar-card.html talk=talk past=false %}
  {% else %}
    {% include seminar-placeholder.html %}
  {% endfor %}
</div>

<h2>Past Talks</h2>
{% assign current_year = site.time | date: "%Y" %}
{% assign past_by_year = site.data.seminars.past | group_by_exp: "talk", "talk.date | date: '%Y'" %}
{% for group in past_by_year %}
<details class="past-year-group"{% if group.name == current_year %} open{% endif %}>
  <summary class="past-year-summary fold-summary"><span class="fold-label-open"><i class="bi bi-chevron-right"></i></span><span class="fold-label-close"><i class="bi bi-chevron-down"></i></span><h3>{{ group.name }}</h3></summary>
  <div class="seminar-full-list past-year-list">
    {% for talk in group.items %}
      {% include seminar-card.html talk=talk past=true %}
    {% endfor %}
  </div>
</details>
{% endfor %}

<h2>Resources</h2>
<p>Join our mailing list for seminar announcements, watch past talks on YouTube, or attend our weekly seminar live via Zoom.</p>
<div class="d-flex flex-wrap gap-2 mt-3">
  <a href="{{ site.mailing_list }}" class="btn btn-primary" target="_blank" rel="noopener"><i class="bi bi-envelope me-1"></i>Join Mailing List</a>
  <a href="{{ site.youtube_archive }}" class="btn btn-outline-primary" target="_blank" rel="noopener"><i class="bi bi-youtube me-1"></i>YouTube Archive</a>
  <a href="{{ site.zoom_link }}" class="btn btn-outline-primary" target="_blank" rel="noopener"><i class="bi bi-camera-video me-1"></i>Zoom Livestream</a>
  <a href="{{ site.calendar_embed }}" class="btn btn-outline-primary" target="_blank" rel="noopener"><i class="bi bi-calendar3 me-1"></i>Google Calendar</a>
  <a href="mailto:{{ site.email }}" class="btn btn-outline-primary"><i class="bi bi-chat me-1"></i>Contact Us</a>
</div>
