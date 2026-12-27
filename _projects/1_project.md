---
layout: page
title: Project 1
description: Can and Bottle Manual Crushing Machine
img: assets/img/full_machine_project_thumb.png
importance: 1
category: work
related_publications: false
---

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">01</span>At a glance</h2>
<div class="row row-cols-2 row-cols-md-4 g-3 mb-4">
    <div class="col"><div class="border rounded p-3 h-100">MECH420 · Mechanical Design</div></div>
    <div class="col"><div class="border rounded p-3 h-100">5-person team</div></div>
    <div class="col"><div class="border rounded p-3 h-100">9:1 gear reduction</div></div>
    <div class="col"><div class="border rounded p-3 h-100">Hand-powered</div></div>
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">02</span>Project &amp; role</h2>
<p>As team lead for a 5-person group in MECH420 (Mechanical Design), I produced the full CAD assembly and manufacturing plan, managed the build, and contributed hands-on to manufacturing alongside the team.</p>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">03</span>Design &amp; mechanism</h2>
<p>The design is a hand-cranked crank-slider mechanism that drives a crusher head down onto bottles or cardboard, built around a chassis-mounted shaft and a 9:1 ratio speed reducer gear train, with bearings supporting each shaft and set screws fixing the gears in place.</p>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">04</span>Design decisions</h2>
<p>Two decisions in particular shaped the final design, both driven by what was actually available to build with, not just what was ideal on paper:</p>
<div class="border rounded p-3 mb-3">
    <p><strong>Bearing adaptation</strong></p>
    <p class="mb-0">The original bearing size called for a bore larger than any drill bit available in the workshop. Rather than hold up the build, we resized to a smaller bearing that we could actually machine the seat for. I'd like to point out that this serves as a reminder that a design isn't finished until it's manufacturable with the tools on hand.</p>
</div>
<div class="border rounded p-3 mb-3">
    <p><strong>Crusher head redesign</strong></p>
    <p class="mb-0">A circular wooden crusher head turned out to be impractical to produce with our manufacturing access, so we redesigned it as a square head — which in turn meant redesigning the crusher guide to match. One constraint cascaded into a second design change, and we had to re-verify the kinematics still worked with the new geometry.</p>
</div>

<p><strong>Result:</strong> The finished machine reliably crushes both bottles and cardboard. A demo video is embedded below.</p>

<!--
To give your project a background in the portfolio page, just add the img tag to the front matter like so:

    ---
    layout: page
    title: project
    description: a project with a background image
    img: /assets/img/12.jpg
    ---
-->

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/side_view.jpeg" title="Side view of the can and bottle crushing machine" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/full_machine.jpeg" title="Full view of the can and bottle crushing machine" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/inside.jpeg" title="Inside the can and bottle crushing machine" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left to right: Side View of the Machine, Front View of the Machine, Close-Up Inside View of the Machine
</div>
<div style="width: 100%; max-width: 600px; margin: 0 auto;">
    <video controls muted preload="metadata" playsinline poster="{{ '/assets/img/full_machine.jpeg' | relative_url }}" class="img-fluid rounded z-depth-1" style="display: block; width: 100%; height: auto; margin: 0 auto;">
        <source src="{{ '/assets/video/overview.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support the video element.
    </video>
    <div class="caption" style="text-align: center;">
        Overview of the Machine
    </div>
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">05</span>How to operate</h2>
<ol>
    <li>A bottle/can or piece of cardboard is placed under the square crusher head and into the 3D printed stabilizer, which keeps it aligned under the crusher head.</li>
    <li>Turn the hand crank. The crank is connected to a gear train that steps down the input speed and increases the torque delivered to the mechanism.</li>
    <li>Crank-slider converts rotation to a crushing stroke.</li>
    <li>The gear train drives a crank-slider linkage, which turns the hand crank's rotary motion into the up-down linear motion of the square crusher head.</li>
    <li>The crusher head compresses the material against the base of the guide, crushing the bottle or flattening the cardboard.</li>
    <li>No motor or power source is needed — the gear reduction means a moderate hand-crank force is enough to generate the force needed to crush rigid materials like bottles.</li>
</ol>
<p><strong>Note:</strong> this build currently handles crushing only; sorting different material types is a planned extension, not yet implemented in this version.</p>

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <video controls preload="metadata" playsinline poster="{{ '/assets/img/full_machine.jpeg' | relative_url }}" class="img-fluid rounded z-depth-1" style="display: block; width: 100%; height: auto;">
            <source src="{{ '/assets/video/bottle_crush.mp4' | relative_url }}" type="video/mp4">
            Your browser does not support the video element.
        </video>
        <div class="caption" style="text-align: center;">
            Demo video
        </div>
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/crushed_bottle.jpeg" title="Crushed bottle after pressing" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">06</span>Future development</h2>
<p>We had originally intended to add a sorting mechanism which entailed moving the white stabilizer part to the corresponding side (left/right) to drop the crushed specimen into the appropriate bin. Due to time constraints and the pressure of juggling both final exams and this project, we had to leave sorting as a future upgrade because it was not the main focus of this project. We used the time we had to focus on the mechanical design of the shafts and gears, selection of bearings, tolerances and fits and actual manufacturing.</p>
