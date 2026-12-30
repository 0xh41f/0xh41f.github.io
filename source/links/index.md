---
title: 友链
layout: page
---

<style>
.links-content {
  margin-top: 1rem;
}

.link-navigation {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
}

.card {
  display: flex;
  align-items: center;
  min-width: 0;
  padding: 10px 20px;
  border-radius: 4px;
  font-size: 1rem;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.card:hover {
  transform: scale(1.05);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.12), 0 0 6px rgba(0, 0, 0, 0.04);
}

.card a {
  border: none;
}

.card .ava {
  flex: 0 0 3rem;
  width: 3rem;
  height: 3rem;
  margin: 0 1em 0 0;
  border-radius: 4px;
  object-fit: cover;
}

.card .card-header {
  min-width: 0;
  width: 100%;
  overflow: hidden;
}

.card .card-header a {
  color: #2bbc8a;
  font-weight: bold;
  text-decoration: none;
}

.card .card-header a:hover {
  color: #d480aa;
}

.card .info {
  min-width: 0;
  overflow: hidden;
  color: #a3a3a3;
  font-size: 14px;
  white-space: nowrap;
  text-overflow: ellipsis;
}

@media screen and (max-width: 600px) {
  .link-navigation {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="links-content">
  <div class="link-navigation">
    <div class="card">
      <a target="_blank" rel="noopener" href="https://github.com/0xh41f">
        <img class="ava" src="/images/logo.png" alt="0xh41f">
      </a>
      <div class="card-header">
        <div>
          <a target="_blank" rel="noopener" href="https://github.com/0xh41f">GitHub</a>
        </div>
        <div class="info">0xh41f 的 GitHub</div>
      </div>
    </div>
  </div>
</div>
