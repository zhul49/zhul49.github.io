---
layout: post
modal-id: 9
date: 2026-12-01
featured: true
# TODO: final title (working title)
title: Teaching a Mobile Robot to Work Around People
subtitle: A pi0.5 vision-language-action policy on a Hello Robot Stretch
img: stretch_hri_thumbnail.gif
hero: stretch_hri_safety_clutter_sbs.mp4
alt: Stretch robot working while a person reaches into the workspace
project-date: Dec 2026
description: "Vision-language-action policy (pi0.5) on a Hello Robot Stretch, trained on real teleop plus a digital twin of the lab, for tasks with a person reaching into the workspace."
tags:
  - Robot Learning
  - VLA / pi0.5
  - Isaac Sim
  - Sim-to-Real
  - HRI
  - Teleoperation
  - Python
  - JAX
# TODO: replace "#" with the GitHub repo URL
github: "#"
---
## Overview

I trained a Hello Robot Stretch to do three tabletop tasks: pick up an object and hold it; put the cube, apple, or can into a box; and put one coloured cup into another. The catch is that a person may be standing at the table and reaching into the workspace while the robot works. The robot keeps going, and only draws its arm back when the person's hand gets close to the gripper.

<!-- TODO: expand the overview (2-4 sentences): why this matters, what makes it hard. -->

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_safety_me_sbs.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Putting the cube in the box while I move things around the table. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

## Real-Robot Data

I built a Meta Quest (WebXR) teleoperation interface and recorder for the Stretch, and used it to collect about 560 real demonstrations across the three tasks. Some of these were recorded with a person interfering, reaching in or moving objects around, so the policy sees what that looks like during training.

<!-- TODO: final demonstration count. -->

<!-- TODO: teleop clip. Save as img/portfolio/stretch_hri_teleop.mp4, then replace the placeholder div below with:
<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_teleop.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">TODO caption</p>
</div>
-->
<div style="text-align: center; margin: 20px 0; padding: 60px 20px; border: 2px dashed #ccc; border-radius: 8px; color: #999;">
  TODO: teleop clip (stretch_hri_teleop.mp4)
</div>

## Policy

The policy is pi0.5, fine-tuned with LoRA on the head and wrist camera images plus the robot state. It outputs an 8-D action (base, lift, extension, wrist, head, gripper) as action chunks at 10 Hz. Training ran on H100s.

<!-- TODO: training details to make public (steps, batch size, LoRA rank, data mix, etc.). -->

## Digital Twin

To get more data, and more people reaching in, than I could record by hand, I rebuilt the lab in Isaac Sim to look like the real one: the table, the objects, the clutter near them, and the lighting. Scripted demonstrations copy how I teleoperate (steering arcs, a slow arm, head tracking), and simulated people move around and reach toward the objects.

<div style="text-align: center; margin: 20px 0;">
  <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env1.jpg" class="img-responsive img-centered" alt="Digital twin of the lab in Isaac Sim" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">The lab rebuilt in Isaac Sim.</p>
</div>

<div style="display: flex; gap: 16px; margin: 20px auto; flex-wrap: nowrap; align-items: flex-start;">
  <div style="flex: 1;">
    <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env2.jpg" class="img-responsive" alt="Digital twin: Stretch at the table" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
  </div>
  <div style="flex: 1;">
    <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env3.jpg" class="img-responsive" alt="Digital twin: room view" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
  </div>
</div>

<div style="display: flex; gap: 16px; margin: 20px auto; flex-wrap: nowrap; align-items: flex-start;">
  <div style="flex: 1;">
    <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env4.jpg" class="img-responsive" alt="Digital twin: objects on the table" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
  </div>
  <div style="flex: 1;">
    <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env5.jpg" class="img-responsive" alt="Digital twin: top-down view" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
  </div>
</div>
<p style="text-align: center; margin-top: -8px; font-size: 0.9em; color: #666;">The table, objects, and clutter from several angles.</p>

<!-- TODO: scripted demo / simulated-person clip, if you want one here. -->

## Results

<!-- TODO: 2-4 sentences on how the policy did on the real robot. -->

<!-- TODO: sim-vs-real side-by-side video. Save as img/portfolio/stretch_hri_sim_vs_real.mp4 and swap in a <video> block like the one in the Overview. -->
<div style="text-align: center; margin: 20px 0; padding: 60px 20px; border: 2px dashed #ccc; border-radius: 8px; color: #999;">
  TODO: sim-vs-real side-by-side (stretch_hri_sim_vs_real.mp4)
</div>

<!-- TODO: fill in the success rates; do not leave the dashes. -->
<div style="overflow-x: auto; margin: 24px 0;">
<table style="border-collapse: collapse; margin: 0 auto; font-size: 1em; min-width: 440px;">
  <thead>
    <tr style="background: #2c3e50; color: #fff;">
      <th style="text-align: left; padding: 12px 28px;">Task</th>
      <th style="text-align: center; padding: 12px 28px;">Real success rate</th>
      <th style="text-align: center; padding: 12px 28px;">Sim success rate</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #e3e8ec;">
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Pick up and hold</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
    </tr>
    <tr style="border-bottom: 1px solid #e3e8ec;">
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Object into box</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
    </tr>
    <tr>
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Cup into cup</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
      <td style="text-align: center; padding: 12px 28px;">&mdash;</td>
    </tr>
  </tbody>
</table>
</div>

## What I Learned and Next Steps

<!-- TODO: 2-4 sentences. -->
TODO
