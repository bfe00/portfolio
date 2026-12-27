---
layout: page
title: Project 2
description: Remote-Controlled Dumper Truck
img: assets/img/dumpertruck.png
importance: 2
category: work
giscus_comments: false
---

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">01</span>At a glance</h2>
<div class="row row-cols-2 row-cols-md-4 g-3 mb-4">
    <div class="col"><div class="border rounded p-3 h-100">6-person team</div></div>
    <div class="col"><div class="border rounded p-3 h-100">25 cm wheels</div></div>
    <div class="col"><div class="border rounded p-3 h-100">2 kg payload</div></div>
    <div class="col"><div class="border rounded p-3 h-100">12 V battery</div></div>
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">02</span>Project &amp; role</h2>
<p>Our team designed and built a remote-controlled dumper truck to steer around a course, drive over 15 cm gaps, carry a 2 kg load, and dump it on command. I mainly worked on manufacturing the truck's parts, including turning, milling, welding, threading, and drilling.</p>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">03</span>Design &amp; mechanism</h2>
<p>The truck uses 25 cm wheels and layered Plexiglas wheel extenders with grip rubber to bridge 15 cm gaps. A drive motor turns an in-house-designed differential and couplers. Steering guides the truck around the course, while two servos actuate a simple, lightweight 4-bar linkage to tip the load from the bed.</p>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">04</span>Design decisions</h2>
<p>The design was shaped by the need to cross gaps, drive reliably, steer through a course, and dump a load on command.</p>
<div class="border rounded p-3 mb-3">
    <p><strong>Wheel extenders</strong></p>
    <p class="mb-0">Layered Plexiglas with grip rubber was used to help the truck bridge 15 cm gaps with its 25 cm wheels.</p>
</div>
<div class="border rounded p-3 mb-3">
    <p><strong>Differential and couplers</strong></p>
    <p class="mb-0">The differential and couplers were designed and made in-house to drive the wheels.</p>
</div>
<div class="border rounded p-3 mb-3">
    <p><strong>4-bar dump mechanism</strong></p>
    <p class="mb-0">Two servos drive a simple, lightweight 4-bar linkage to tip the bed and dump the load on command.</p>
</div>
<div class="border rounded p-3 mb-3">
    <p><strong>Steering mechanism</strong></p>
    <p class="mb-0">Steering was incorporated into the truck's design from the start to control its direction around the course.</p>
</div>

<p><strong>Result:</strong> The design brings together gap-crossing wheel extenders, a 2 kg dumping payload, and steering for course navigation.</p>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/wheel_coupler.png" title="Wheel coupler" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/3d_parts_truck.png" title="3D-printed truck parts" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/truck_bed.png" title="Truck bed" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left to Right: Wheel Coupler, 3D printed parts, Truck Bed
</div>
<h3>How it works</h3>
<ol>
    <li>A 12 V battery supplies the electronics.</li>
    <li>The controller sends drive commands through the motor driver to the drive motor, which powers the differential and wheels.</li>
    <li>Two servos, rated at 13 kg·cm each, actuate the 4-bar linkage to tip the bed and dump the load.</li>
    <li>The steering mechanism controls the truck's direction around the course.</li>
</ol>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        <video class="img-fluid rounded z-depth-1" controls preload="none" playsinline aria-label="Driving demo">
            <source src="{{ '/assets/video/driving_demo.mp4' | relative_url }}" type="video/mp4">
            Your browser does not support HTML video.
        </video>
        <div class="caption">Driving demo</div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        <video class="img-fluid rounded z-depth-1" controls preload="none" playsinline aria-label="Differential demo">
            <source src="{{ '/assets/video/differential_demo.mp4' | relative_url }}" type="video/mp4">
            Your browser does not support HTML video.
        </video>
        <div class="caption">Differential demo</div>
    </div>
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">05</span>Manufacturing &amp; operation</h2>
<h3>From CAD to parts</h3>
<div class="row row-cols-1 row-cols-sm-2 row-cols-lg-5 g-3 mb-4">
    <div class="col"><div class="border rounded p-3 h-100"><strong>1. Design in CAD</strong><p class="mb-0">Every part was modeled and checked in the full assembly.</p></div></div>
    <div class="col"><div class="border rounded p-3 h-100"><strong>2. Prepare</strong><p class="mb-0">Drawings, tolerances, and a suitable process were prepared for each part.</p></div></div>
    <div class="col"><div class="border rounded p-3 h-100"><strong>3. Manufacture</strong><p class="mb-0">Parts were cut, machined, and 3D-printed by the team.</p></div></div>
    <div class="col"><div class="border rounded p-3 h-100"><strong>4. Fit and test</strong><p class="mb-0">Each subsystem was dry-fitted, adjusted, and tested.</p></div></div>
    <div class="col"><div class="border rounded p-3 h-100"><strong>5. Iterate</strong><p class="mb-0">Assemblies were refined until they fit and moved as intended.</p></div></div>
</div>
<p>The wheel couplers were turned, threaded, and milled from low-carbon steel. The sheet-metal chassis was brazed.</p>

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <video class="img-fluid rounded z-depth-1" controls preload="none" playsinline aria-label="Dumping demo">
            <source src="{{ '/assets/video/dumping_demo.mp4' | relative_url }}" type="video/mp4">
            Your browser does not support HTML video.
        </video>
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/cad_truck.png" title="SolidWorks model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Dumping demo &amp; SolidWorks Model
</div>

<h2 class="border-bottom pb-2 mb-3"><span aria-hidden="true" class="text-muted" style="display: inline-flex; align-items: center; justify-content: center; width: 1.5rem; height: 1.5rem; margin-right: 0.6rem; border: 1px solid var(--global-divider-color); border-radius: 2px; font-size: 0.55em; font-weight: 500; vertical-align: middle;">06</span>Future development</h2>
<p>Replace the 3D-printed differential gears with real gears; the printed gears caused problems and broke.</p>
