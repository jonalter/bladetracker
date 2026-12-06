---
layout: home
title: "BladeTracker: Skate Sharpening Log App for iPhone & iPad"
description: "Log every skate sharpening: hollow (ROH), shop, cost, blade swaps and how the edges felt. Free iPhone and iPad app for hockey players and figure skaters."
---
<div class="home-wrapper">
  <h1 class="page-title">Skate sharpening log for iPhone and iPad</h1>
  <p class="lede">BladeTracker is a free iPhone and iPad app that logs every skate sharpening: the date, the hollow (ROH), who sharpened your blades and what it cost.</p>
  <p class="lede">BladeTracker keeps your steel ready for game time with a clean, always-synced log of sharpenings, installs, and notes. Built for hockey players who never want to wonder when they last touched their edges.</p>

  <div class="hero-surface">
    <div class="hero-grid">
      <div class="hero-copy">
        <p class="lede">Know exactly how each pair of blades is performing, who sharpened them, and when it’s time for fresh steel.</p>
        <div class="feature-grid">
          <div class="feature">
            <p class="feature-title">Sharpenings</p>
            <p class="feature-text">Log the hollow (ROH), shop/tech, and cost so you never guess again.</p>
          </div>
          <div class="feature">
            <p class="feature-title">Installs &amp; swaps</p>
            <p class="feature-text">Track which blades are mounted and when you swap blades.</p>
          </div>
          <div class="feature">
            <p class="feature-title">Performance notes</p>
            <p class="feature-text">Capture bite, glide, and feel right after you skate.</p>
          </div>
          <div class="feature">
            <p class="feature-title">Cloud sync</p>
            <p class="feature-text">Your blade log stays in step across iPhone and iPad.</p>
          </div>
        </div>
        <div class="cta-row">
          <a href="{% include appstore-url.html ct="home-hero" %}" class="app-store" rel="external nofollow">
            <img src="{{ '/assets/app-store-black.svg' | prepend: site.baseurl }}" alt="Download on the App Store">
          </a>
          <span class="secondary-note">Built for players who sharpen on a schedule, not a guess.</span>
        </div>
      </div>
      <div class="hero-cards">
        <div class="preview-card highlight">
          <div class="badge">Sharp &amp; ready</div>
          <div class="blade-row">
            <div>
              <p class="label">Current Hollow</p>
              <p class="value">5/8”</p>
            </div>
            <div>
              <p class="label">Last Sharpened</p>
              <p class="value">9 days ago</p>
            </div>
          </div>
          <p class="note">Add a sharpening, capture the shop, radius, and how the edges felt on the ice.</p>
        </div>
        <div class="preview-card list">
          <h4>Blade log</h4>
          <ul>
            <li><span>Performance note — perfect</span><span class="meta">8 days ago</span></li>
            <li><span>Sharpen — 5/8" by George</span><span class="meta">9 days ago</span></li>
            <li><span>Performance note — too much bite</span><span class="meta">11 days ago</span></li>
            <li><span>Sharpen — 1/2" by Max</span><span class="meta">18 days ago</span></li>
          </ul>
        </div>
      </div>
    </div>
  </div>

  <nav class="guides-line" aria-label="Guides">
    <span class="guides-label">Guides</span>
    {%- for guide in site.data.guides %}
    <a href="{{ guide.url | prepend: site.baseurl }}">{{ guide.title }}</a>
    {%- endfor %}
  </nav>

  <div class="content-section">
    <h2>Why Track Your Blade Sharpenings?</h2>
    <p>Every ice hockey player knows that blade maintenance is critical to on-ice performance. But tracking when your skates were sharpened, what hollow was used, which shop did the work, and how your blades felt afterward? That's where BladeTracker comes in.</p>

    <h3>Built for Hockey Players Who Take Their Edge Seriously</h3>
    <p>Whether you're a competitive hockey player, beer league enthusiast, or skate parent managing multiple sets of steel, BladeTracker helps you:</p>
    <ul>
      <li><strong>Never Forget When You Sharpened</strong> — Log every sharpening with date, hollow (ROH), shop/tech name, and cost</li>
      <li><strong>Track Multiple Pairs of Blades</strong> — Manage tournament steel, practice blades, and backup pairs all in one place</li>
      <li><strong>Know When to Swap</strong> — See exactly when blades were installed or removed from your skates</li>
      <li><strong>Remember How They Felt</strong> — Add performance notes after skating to track bite, glide, and edge quality</li>
      <li><strong>Sync Across Devices</strong> — Your blade history stays in sync across iPhone and iPad with iCloud</li>
    </ul>

    <h2>Features Hockey Players Love</h2>

    <h3>Sharpening History That Sticks</h3>
    <p>Record every detail: hollow (ROH, radius of hollow: 5/8", 1/2", custom), who sharpened them, cost, and optional notes. See your complete sharpening timeline at a glance.</p>

    <h3>Blade Swap Tracking</h3>
    <p>Installing fresh steel for playoffs? Swapping back to practice blades? Log every install and removal with dates and optional notes about why you made the swap.</p>

    <h3>Performance Notes</h3>
    <p>Capture how your edges felt right after stepping off the ice: "Perfect bite", "Getting dull", "Lost edge mid-game". Build a history of what works.</p>

    <h3>Multiple Blade Management</h3>
    <p>Track as many pairs of steel as you own. Mark blades that need sharpening. Retire old blades while preserving their history.</p>

    <h3>iCloud Sync</h3>
    <p>Your sharpening log automatically syncs between iPhone and iPad. Update on one device, see it everywhere.</p>

    <h2>Who Uses BladeTracker?</h2>
    <ul>
      <li><strong>Competitive Hockey Players</strong> tracking tournament vs practice steel</li>
      <li><strong>Beer League Players</strong> who sharpen on a schedule, not a guess</li>
      <li><strong>Hockey Parents</strong> managing multiple kids' blade sets</li>
      <li><strong>Figure Skaters</strong> (yes, it works for figure skating blades too!)</li>
      <li><strong>Hockey Coaches</strong> tracking team equipment maintenance</li>
    </ul>

    <h2>Simple. Clean. Built for the Rink.</h2>
    <p>No clutter. No complexity. Just a clean, fast logbook for your blade maintenance. Available now for iPhone and iPad.</p>

    <div class="cta-bottom">
      <a href="{% include appstore-url.html ct="home-footer" %}" class="app-store" rel="external nofollow">
        <img src="{{ '/assets/app-store-black.svg' | prepend: site.baseurl }}" alt="Download on the App Store">
      </a>
    </div>
  </div>
</div>

<style>
.content-section {
  max-width: 800px;
  margin: 60px auto;
  padding: 0 20px;
  line-height: 1.6;
}
.content-section h2 {
  font-size: 2em;
  margin: 40px 0 20px;
  color: #111;
}
.content-section h3 {
  font-size: 1.5em;
  margin: 30px 0 15px;
  color: #333;
}
.content-section p {
  margin: 15px 0;
  color: #444;
  font-size: 1.1em;
}
.content-section ul {
  margin: 15px 0;
  padding-left: 20px;
}
.content-section ul li {
  margin: 10px 0;
  color: #444;
  font-size: 1.05em;
}
.guides-line {
  margin: 22px 0 0;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 6px 18px;
  font-size: 1em;
}
.guides-label {
  font-weight: 700;
  color: #0a1f3d;
}
.guides-line a {
  text-decoration: underline;
  text-underline-offset: 2px;
}
.cta-bottom {
  margin: 40px 0;
  text-align: center;
}
.cta-bottom .app-store img {
  height: 50px;
}
</style>
