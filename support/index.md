---
layout: default
title: "BladeTracker Support: Help and FAQ"
description: How to add skates and blades, log a sharpening, track swaps and sync with iCloud. Answers to common BladeTracker questions, plus how to reach the developer.
---
<h1 class="page-title">Support</h1>

<p class="support-links">
  <a href="#getting-started">Getting started</a> ·
  <a href="#tips">Tips</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#need-help">Need help</a>
</p>

<style>
.support-links {
  margin: 0 0 10px;
  font-size: 1em;
  display: flex;
  flex-wrap: wrap;
  gap: 8px 12px;
}

.support-wrapper {
  width: 100%;
  max-width: 1040px;
  margin: 0 auto;
  clear: both;
  padding: 0 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}
.support-grid {
  display: flex !important;
  flex-direction: column;
  gap: 20px;
  width: 100%;
  align-items: center;
  box-sizing: border-box;
  padding: 0 6px;
}
.support-card {
  width: 100%;
  max-width: 720px;
  text-align: left;
}
.support-card.callout {
  max-width: 100%;
}

@media (max-width: 660px) {
  .support-links {
    font-size: 0.95em;
    gap: 6px 10px;
  }
  .support-wrapper {
    padding: 0 14px;
    align-items: center;
  }
  .support-card {
    padding: 16px;
    text-align: left;
    max-width: 700px;
    width: calc(100% - 18px);
  }
  .list-steps li,
  .list-tips li {
    padding: 12px;
  }
}

@media (max-width: 1400px) {
  .support-wrapper {
    max-width: 760px;
    padding: 0 12px;
  }
  .support-card {
    max-width: 640px;
    width: calc(100% - 24px);
  }
  .support-card.callout {
    max-width: 640px;
  }
}
</style>

<div class="support-wrapper">
  <div class="support-grid">
    <div class="support-card" id="getting-started">
      <h4>Getting started</h4>
      <ul class="list-steps">
        <li><span class="step-label">Add your skates and blades</span><span class="step-text">Create a blade for each set of steel you skate on (tournament, practice, backup).</span></li>
        <li><span class="step-label">Log a sharpening</span><span class="step-text">Record the hollow (ROH), shop/tech, and cost so you always know who touched your edges.</span></li>
        <li><span class="step-label">Install or swap</span><span class="step-text">Track when a set was mounted or pulled off your holders.</span></li>
        <li><span class="step-label">Performance notes</span><span class="step-text">Capture how the edges felt after a skate—bite, glide, or anything off.</span></li>
      </ul>
    </div>

    <div class="support-card" id="tips">
      <h4>Tips for staying dialed in</h4>
      <ul class="list-tips">
        <li><strong>Save the tech/shop</strong> on every sharpening so you can spot patterns.</li>
        <li><strong>Use performance notes</strong> after each session for quick memory of how the hollow felt.</li>
        <li><strong>Create a “tournament set”</strong> with a different hollow and swap it in/out as you need.</li>
        <li><strong>Retire blades</strong> instead of deleting them to preserve history.</li>
      </ul>
    </div>

    <div class="support-card faq" id="faq">
      <h4>FAQ</h4>
      <div class="qa">
        <p class="q">How do I change the hollow on a sharpening entry?</p>
        <p class="a">Edit the sharpening record and update the hollow value—your log will keep the full history.</p>
      </div>
      <div class="qa">
        <p class="q">Can I sync between devices?</p>
        <p class="a">Yes. BladeTracker uses iCloud, so your sharpening history stays in step across iPhone and iPad.</p>
      </div>
      <div class="qa">
        <p class="q">What if the app is missing a feature I want?</p>
        <p class="a">Tell me what you need at <a href="mailto:{{ site.email_support }}">{{ site.email_support }}</a>. I prioritize requests from players.</p>
      </div>
      <div class="qa">
        <p class="q">How do I track multiple pairs of blades?</p>
        <p class="a">Add a blade entry for each set and use install records to know which blades are currently in your skates.</p>
      </div>
      <div class="qa">
        <p class="q">How do I track multiple pairs of skates?</p>
        <p class="a">Go to the Settings > Manage Skates > Add Skates. You will need to add blades to your skates. You can Add Blades in Settings > Manage Blades.</p>
      </div>
      <div class="qa">
        <p class="q">How do you distinguish between identical sets of steel?</p>
        <p class="a">I use an engraving pen. I mark each set in the same spot so I can find it easily. The pen leaves enough mark that you can see it well and it won’t come off.</p>
      </div>
    </div>

    <div class="support-card callout" id="need-help">
      <h4>Need help?</h4>
      <p>Just <a href="mailto:{{ site.email_support }}">email me</a> and I'll take care of you.</p>
    </div>
  </div>
</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How do I change the hollow on a sharpening entry?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Edit the sharpening record and update the hollow value—your log will keep the full history."
      }
    },
    {
      "@type": "Question",
      "name": "Can I sync BladeTracker between devices?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. BladeTracker uses iCloud, so your sharpening history stays in step across iPhone and iPad automatically."
      }
    },
    {
      "@type": "Question",
      "name": "How do I track multiple pairs of blades?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Add a blade entry for each set of steel you own and use install records to track which blades are currently mounted in your skates."
      }
    },
    {
      "@type": "Question",
      "name": "How do I track multiple pairs of skates?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to Settings > Manage Skates > Add Skates. You will need to add blades to your skates. You can add blades in Settings > Manage Blades."
      }
    },
    {
      "@type": "Question",
      "name": "How do you distinguish between identical sets of steel?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Use an engraving pen to mark each set in the same spot. The pen leaves enough of a mark that you can see it well and it won't come off."
      }
    },
    {
      "@type": "Question",
      "name": "Does BladeTracker work for figure skating blades?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes! While BladeTracker is designed for ice hockey players, it works perfectly for tracking figure skating blade sharpenings and maintenance as well."
      }
    }
  ]
}
</script>
