---
layout: product
title: DDX Process Workflow | Configurable Enterprise Workflow Platform
description: DDX Process Workflow is a configurable enterprise workflow platform for structured submission, review, revision, approval, and administrative processes.
permalink: /
---

{% include hero.html %}

<section class="section overview-section" id="overview" aria-labelledby="overview-title">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">One connected environment</p>
      <h2 id="overview-title">One platform. From submission to decision.</h2>
      <p>DDX brings workflow configuration, structured forms, review, revision management, history, and administration together around the work moving through a process.</p>
    </div>
    <div class="capability-grid">
      <article class="capability-card">
        <span class="capability-label">Configure</span>
        <h3>Shape the process</h3>
        <ul><li>Forms</li><li>Workflows</li><li>States</li><li>Actions</li></ul>
      </article>
      <article class="capability-card">
        <span class="capability-label">Manage</span>
        <h3>Keep work in view</h3>
        <ul><li>Dashboards</li><li>Submissions</li><li>Role-based views</li><li>Progress</li></ul>
      </article>
      <article class="capability-card">
        <span class="capability-label">Collaborate</span>
        <h3>Move review forward</h3>
        <ul><li>Review threads</li><li>Requested changes</li><li>Resubmissions</li><li>Structured review</li></ul>
      </article>
      <article class="capability-card">
        <span class="capability-label">Track</span>
        <h3>Understand what changed</h3>
        <ul><li>Workflow history</li><li>Change history</li><li>Revision visibility</li><li>Activity tracking</li></ul>
      </article>
    </div>
  </div>
</section>

{% include workflow.html %}

<section class="product-video" id="demo">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">See DDX in action</p>
      <h2>See how DDX Process Workflow works</h2>
      <p>
        Get a quick look at DDX Process Workflow and see how the platform brings structured workflows, reviews, and process visibility together.
      </p>
    </div>
    <div class="video-wrapper">
      <iframe
        src="https://www.youtube-nocookie.com/embed/TXy9S30Ite0"
        title="DDX Process Workflow overview"
        loading="lazy"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen>
      </iframe>
    </div>
  </div>
</section>

<section class="screenshots-section" id="product-views" aria-labelledby="screenshots-title">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">Inside the platform</p>
      <h2 id="screenshots-title">A closer look at DDX.</h2>
      <p>Product views make the configured process, review activity, and administration easier to understand. These previews will show approved DDX screenshots when they are available.</p>
    </div>
    <div class="screenshot-grid">
      {% for screenshot in site.data.screenshots %}
        {% include screenshot-card.html screenshot=screenshot %}
      {% endfor %}
    </div>
  </div>
</section>

<section class="section platform-section" id="platform" aria-labelledby="platform-title">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">Platform capabilities</p>
      <h2 id="platform-title">Built around configurable workflow.</h2>
      <p>DDX provides connected tools to define processes, guide participants, and administer configured workflow applications.</p>
    </div>
    <div class="platform-grid">
      {% for feature in site.data.features %}
        {% include feature-card.html feature=feature %}
      {% endfor %}
    </div>
    <p class="platform-footnote">AI-assisted configuration is one capability within the platform, not the product's primary purpose.</p>
  </div>
</section>

<section class="section research-section" id="research-compliance" aria-labelledby="research-title">
  <div class="container research-layout">
    <div class="research-copy">
      <p class="eyebrow">Developed application</p>
      <h2 id="research-title">A developed use case for research compliance.</h2>
      <p>DDX demonstrates structured research-compliance workflows, including IACUC- and IRB-style processes. Protocol intake, review, requested changes, resubmission, decision, and history illustrate how the configurable workflow foundation can support a defined institutional process.</p>
      <p class="research-callout">Research compliance is an application of the platform. This description does not imply regulatory certification or a compliance determination.</p>
    </div>
    <div class="research-capabilities" aria-label="Research workflow capabilities">
      <div class="research-item"><span aria-hidden="true">01</span><p>Protocol and submission intake</p></div>
      <div class="research-item"><span aria-hidden="true">02</span><p>Structured forms and review routing</p></div>
      <div class="research-item"><span aria-hidden="true">03</span><p>Review conversations and requested changes</p></div>
      <div class="research-item"><span aria-hidden="true">04</span><p>Resubmission and approval steps</p></div>
      <div class="research-item"><span aria-hidden="true">05</span><p>Workflow history and activity</p></div>
      <div class="research-item"><span aria-hidden="true">06</span><p>Revision and change tracking</p></div>
    </div>
  </div>
</section>

<section class="section admin-section" id="administration" aria-labelledby="admin-title">
  <div class="container admin-layout">
    <div class="admin-copy">
      <p class="eyebrow eyebrow-light">Administration</p>
      <h2 id="admin-title">Configuration without losing control.</h2>
      <p>Administrative areas bring configuration and operational tools together, including the settings used to define application data and workflow behavior.</p>
      <ul class="admin-list">
        <li>Data configuration</li>
        <li>Workflow configuration</li>
        <li>Authentication configuration</li>
        <li>API-related administration</li>
        <li>Scheduled tasks</li>
        <li>Administrative tools</li>
      </ul>
    </div>
    <div class="admin-visual" aria-label="Illustrative grouping of administration areas, not a product screenshot">
      <div class="admin-visual-title"><span aria-hidden="true">⚙</span> Administration areas</div>
      <div class="admin-menu">
        <div>Data configuration<small>Application structures</small></div>
        <div>Workflow configuration<small>States and actions</small></div>
        <div>Authentication<small>Access settings</small></div>
        <div>Administrative tools<small>System operations</small></div>
      </div>
      <p class="admin-disclaimer">Illustrative grouping — not a product screenshot.</p>
    </div>
  </div>
</section>

<section class="section deployment-section" id="deployment" aria-labelledby="deployment-title">
  <div class="container deployment-layout">
    <div class="deployment-copy">
      <p class="eyebrow">Deployment</p>
      <h2 id="deployment-title">Designed for controlled enterprise deployment.</h2>
      <p>DDX is designed for organizations that want workflow functionality deployed within a controlled application environment. Deployment discussions can address an organization's operational requirements and environment.</p>
      <p>Specific architecture, infrastructure, and security details are discussed in context rather than published as unsupported general claims.</p>
    </div>
    <div class="deployment-points">
      <div class="deployment-point"><span aria-hidden="true">—</span><span>Deployment approach considered alongside organizational needs</span></div>
      <div class="deployment-point"><span aria-hidden="true">—</span><span>High-level product discussion without exposing internal infrastructure</span></div>
      <div class="deployment-point"><span aria-hidden="true">—</span><span>No unsupported certification or uptime claims</span></div>
    </div>
  </div>
</section>

<section class="why-section" aria-labelledby="why-title">
  <div class="container">
    <div class="why-heading">
      <p class="eyebrow">Why DDX</p>
      <h2 id="why-title">From fragmented review to connected workflow.</h2>
    </div>
    <div class="why-grid">
      <article class="why-card"><h3>CLARITY</h3><p>Give participants visibility into workflow progress and the actions available to them.</p></article>
      <article class="why-card"><h3>COLLABORATION</h3><p>Keep review discussions, requested changes, revisions, and workflow activity connected to the underlying record.</p></article>
      <article class="why-card"><h3>TRACEABILITY</h3><p>Maintain workflow and change-history information that makes it easier to understand how a record progressed.</p></article>
    </div>
  </div>
</section>

{% include cta.html %}
