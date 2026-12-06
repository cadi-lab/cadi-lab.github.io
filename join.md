---
layout: default
title: Join Us
permalink: /join/
---

<div class="page-header">
  <h1>Join CADI Lab</h1>
  <p>We are always looking for motivated students to join our research team.</p>
</div>

<div class="container page-content" style="max-width: 800px;">

<h2 style="margin-top: 2rem; font-size: 1.3rem;">Who We're Looking For</h2>
<p style="color: var(--text-muted); line-height: 1.8; margin-bottom: 1.5rem;">
  CADI Lab welcomes students who are passionate about understanding how digital platforms and technology design affect human behavior and market outcomes. We value intellectual curiosity, methodological rigor, and collaborative spirit.
</p>

<h2 style="font-size: 1.3rem;">Prospective Graduate Students</h2>
<p style="color: var(--text-muted); line-height: 1.8; margin-bottom: 1.5rem;">
  If you are interested in pursuing an M.S. or Ph.D. at National Tsing Hua University under Professor Yoo's supervision, please review the guidelines and research areas on the PI's homepage before reaching out.
</p>

<h2 style="font-size: 1.3rem;">Undergraduate Research Assistants</h2>
<p style="color: var(--text-muted); line-height: 1.8; margin-bottom: 2rem;">
  NTHU undergraduates interested in gaining research experience are encouraged to contact Professor Yoo directly via email.
</p>

<div class="visit-us" style="margin-top: 2rem;">
  <h2 style="font-size: 1.3rem;"><i class="fa-solid fa-location-dot" style="color: var(--secondary); margin-right: 0.4rem;"></i> Visit Us</h2>
  {% assign addr = site.data.lab_members.professor.address %}
  <p style="color: var(--text-muted); line-height: 1.8; margin-bottom: 1rem;">
    {{ addr.line1 }}, {{ addr.line2 }}<br>
    {{ addr.line3 }}, {{ addr.line4 }}
  </p>
  <div style="border-radius: 12px; overflow: hidden; border: 1px solid var(--border);">
    <iframe
      src="https://maps.google.com/maps?q=TSMC+Building,+National+Tsing+Hua+University,+Hsinchu,+Taiwan&t=&z=17&ie=UTF8&iwloc=B&output=embed"
      width="100%"
      height="300"
      style="border:0; display: block;"
      allowfullscreen=""
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade">
    </iframe>
  </div>
</div>

<div class="cta-banner" style="margin-top: 2rem;">
  <h3>Ready to Connect?</h3>
  <p>Please include your CV, transcript, and a brief description of your research interests when reaching out.</p>
  <div style="display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;">
    <a href="mailto:{{ site.pi_email }}" class="btn">
      <i class="fa-solid fa-envelope"></i> Email the PI
    </a>
    <a href="{{ site.pi_homepage }}" target="_blank" class="btn btn-outline">
      <i class="fa-solid fa-globe"></i> PI Homepage
    </a>
  </div>
</div>


<div id="lab-forms" style="margin-top: 2.5rem; padding: 1.5rem 1.75rem; background: var(--card-bg); border: 1px solid var(--border); border-radius: 12px;">
  <h2 style="margin-top: 0; margin-bottom: 0.6rem; font-size: 1.25rem;">
    <i class="fa-solid fa-file-signature" style="color: var(--secondary); margin-right: 0.4rem;"></i> For Lab Members: Research Data NDA Form
  </h2>
  <p style="color: var(--text-muted); line-height: 1.75; margin-bottom: 1.1rem;">
    Before working with any proprietary or restricted research dataset in CADI Lab, lab members (M.S. students, Ph.D. students, and research assistants) must complete, sign, and return our standard Research Data Confidentiality and Non-Disclosure Agreement (NDA) to the PI via NTHU email.
  </p>
  <div style="display: flex; gap: 0.75rem; flex-wrap: wrap;">
    <a href="{{ '/assets/forms/CADI_Lab_Research_Data_NDA_Form.pdf' | relative_url }}" target="_blank" class="btn btn-sm btn-primary">
      <i class="fa-solid fa-file-pdf"></i> Download NDA Form (PDF)
    </a>
    <a href="{{ '/assets/forms/CADI_Lab_Research_Data_NDA_Form.docx' | relative_url }}" class="btn btn-sm btn-outline">
      <i class="fa-solid fa-file-word"></i> Download NDA Form (Word)
    </a>
  </div>
</div>

</div>
