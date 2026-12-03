
layout: page
title: travelog
permalink:
---

<h1>Travelog</h1>
<h2>my backpacking and bicycling adventures<br><span style="font-size: 0.8em;">with some personal finance</span></h2>

<!-- in support of search functionality -->

<!-- HTML elements for search -->
<input type="text" id="search-input" placeholder="Search blog posts...">
<ul id="results-container"></ul>

<!-- include the actual script -->
<script src="https://unpkg.com/simple-jekyll-search@latest/dest/simple-jekyll-search.min.js"></script>

<!-- call the search script based on values in search input field -->
<script>
  SimpleJekyllSearch({
    searchInput: document.getElementById('search-input'),
    resultsContainer: document.getElementById('results-container'),
    json: '/search.json',
    searchResultTemplate: '<li><a href="{url}">{title}</a></li>'
  })
</script>

<ul id="post-list">
  {% for post in paginator.posts %}
  <li>
    <span class="post-date">{{ post.date | date: "%Y-%m-%d:" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
  {% endfor %}
</ul>

{% if paginator.total_pages > 1 %}

<div class="pagination">
  {% if paginator.previous_page %}
  <a href="{{ paginator.previous_page_path | relative_url }}">&laquo; Prev</a>
  {% else %}
  <span>&laquo; Prev</span>
  {% endif %}

  {% for page in (1..paginator.total_pages) %}
  {% if page == paginator.page %}
  <em>{{ page }}</em>
  {% elsif page == 1 %}
  <a href="{{ site.paginate_path | relative_url | replace: 'page:num/', '' }}">{{ page }}</a>
  {% else %}
  <a href="{{ site.paginate_path | relative_url | replace: ':num', page }}">{{ page }}</a>
  {% endif %}
  {% endfor %}

  {% if paginator.next_page %}
  <a href="{{ paginator.next_page_path | relative_url }}">Next &raquo;</a>
  {% else %}
  <span>Next &raquo;</span>
  {% endif %}

</div>
{% endif %}

<p style="text-align: center;">view <a href="/all.html"><b>all posts</b></a> on one page</p>