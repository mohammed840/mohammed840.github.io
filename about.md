---
layout: null
permalink: /about/
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="description" content="Mohammed Alshehri — founder and researcher building training data for knowledge work to accelerate frontier model development." />
    <title>Mohammed Alshehri</title>
    <link rel="stylesheet" href="{{ '/assets/profile.css' | relative_url }}?v={{ site.time | date: '%s' }}" />
  </head>
  <body>
    <main class="profile-shell">
      <header class="profile-header">
        <h1>Mohammed Alshehri</h1>
        <p class="intro">
          Founder and researcher building training data for knowledge work to accelerate frontier model development.
        </p>
      </header>

      <section class="accordion" aria-label="Profile sections">
        <details open>
          <summary>About</summary>
          <div class="section-copy">
            <p>
              I grew up between Dublin and London. I’m curious, eager to learn, and take more risks than most.
              I make more mistakes along the way, but learn quickly and adapt.
            </p>
            <p>
              Previously, I worked with <a href="https://www.primeintellect.ai/" target="_blank" rel="noreferrer">Prime Intellect</a>
              and on ML Bench at <a href="https://datacurve.ai/" target="_blank" rel="noreferrer">Datacurve</a>. My research interests include reinforcement learning, agent evaluation, and how to measure
              whether models are getting better at the work people need them to do.
            </p>
          </div>
        </details>

        <details>
          <summary>Projects</summary>
          <div class="section-copy">
            <p>Research projects, experiments, and papers on reinforcement learning, agents, and evaluation.</p>
            <div class="item-list">
              {% assign projects_sorted = site.projects | sort: "date" | reverse %}
              {% for project in projects_sorted %}
              <a class="item" href="{{ project.url | relative_url }}">
                <span class="item-title">{{ project.title }}</span>
                {% if project.description %}<span class="item-description">{{ project.description }}</span>{% endif %}
                <span class="item-action">Read project →</span>
              </a>
              {% endfor %}
            </div>
          </div>
        </details>

        <details>
          <summary>Blogs</summary>
          <div class="section-copy">
            <p>Notes on RL, long-horizon reasoning, research infrastructure, and building AI systems.</p>
            <div class="item-list">
              {% assign blogs_sorted = site.blogs | sort: "date" | reverse %}
              {% assign pinned = "" | split: "" %}
              {% assign regular = "" | split: "" %}
              {% for blog in blogs_sorted %}
                {% if blog.pinned %}
                  {% assign pinned = pinned | push: blog %}
                {% else %}
                  {% assign regular = regular | push: blog %}
                {% endif %}
              {% endfor %}
              {% for blog in pinned %}
              <a class="item" href="{{ blog.url | relative_url }}">
                <span class="item-title">📌 {{ blog.title }}</span>
                {% if blog.description %}<span class="item-description">{{ blog.description }}</span>{% endif %}
                <span class="item-action">Read blog →</span>
              </a>
              {% endfor %}
              {% for blog in regular %}
              <a class="item" href="{{ blog.url | relative_url }}">
                <span class="item-title">{{ blog.title }}</span>
                {% if blog.description %}<span class="item-description">{{ blog.description }}</span>{% endif %}
                <span class="item-action">Read blog →</span>
              </a>
              {% endfor %}
            </div>
          </div>
        </details>

        <details>
          <summary>Reading</summary>
          <div class="bookshelf" markdown="0">
            <div class="books">
              {% for book in site.data.reading %}
              <button type="button" class="book" title="{{ book.title | escape }}" style="--cloth: {{ book.color }}">
                <span>{{ book.title | escape }}</span>
                <img loading="lazy" draggable="false" alt="" src="https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/books/{{ book.cover }}._SY475_.jpg" />
              </button>
              {% endfor %}
            </div>
            <div class="shelf-controls">
              <button type="button" aria-label="Previous books">←</button>
              <button type="button" aria-label="Next books">→</button>
            </div>
            <div class="book-notes">
              {% for book in site.data.reading %}
              <article tabindex="-1">
                <img loading="lazy" alt="" src="https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/books/{{ book.cover }}._SY475_.jpg" />
                <div>
                  <h3>{{ book.title | escape }}</h3>
                  <div class="book-meta">
                    <span>{{ book.author | escape }}</span>
                    Read: {{ book.finished | default: "—" }} · Rating: {{ book.rating | default: "—" }}/10
                  </div>
                  <p>{{ book.thoughts | default: "Notes coming soon." | escape | newline_to_br }}</p>
                </div>
              </article>
              {% endfor %}
            </div>
          </div>
        </details>
      </section>

      <div class="signal-rule" aria-label="Upward reward signal">
        <svg viewBox="0 0 240 42" role="img" aria-labelledby="signal-title">
          <title id="signal-title">An upward reward signal</title>
          <path class="signal-baseline" d="M2 35H238" />
          <path class="signal-path" d="M2 33 L22 31 L38 34 L55 27 L72 29 L89 22 L105 25 L122 17 L140 20 L157 12 L174 16 L193 7 L210 10 L238 2" />
        </svg>
      </div>

      <footer class="profile-footer">
        <a href="https://github.com/mohammed840" target="_blank" rel="noreferrer">GitHub</a>
        <a href="https://www.linkedin.com/in/mohammed-alshehri-0a8ab81b1/" target="_blank" rel="noreferrer">LinkedIn</a>
        <a href="https://x.com/M0EGPT" target="_blank" rel="noreferrer">X</a>
        <a href="https://www.goodreads.com/user/show/196070681-mohammed-alshehri" target="_blank" rel="noreferrer">Goodreads</a>
      </footer>
    </main>

    <button class="chess-launcher" type="button" aria-expanded="false" aria-controls="chess-widget">♞ Play chess</button>
    <section id="chess-widget" class="chess-widget" aria-label="Play chess" hidden>
      <div class="chess-widget-header">
        <div>
          <strong>Chess · RL agent</strong>
          <span class="chess-status" aria-live="polite">Loading…</span>
        </div>
        <button class="chess-close" type="button" aria-label="Close chess game">×</button>
      </div>
      <div class="chess-board" role="grid" aria-label="Chess board"></div>
      <div class="chess-controls">
        <button class="chess-new" type="button">New game</button>
      </div>
    </section>
    <script src="{{ '/assets/js/profile.js' | relative_url }}?v={{ site.time | date: '%s' }}"></script>
  </body>
</html>
