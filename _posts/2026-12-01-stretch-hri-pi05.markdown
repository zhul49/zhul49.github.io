---
layout: post
modal-id: 9
date: 2026-12-01
featured: true
title: Human-Aware Mobile Manipulation
subtitle: A pi0.5 vision-language-action policy on a Hello Robot Stretch
img: stretch_hri_thumbnail.gif
hero: stretch_hri_safety_me_sbs.mp4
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
<!-- TODO: all "Lorem ipsum" paragraphs below are filler. Replace them with real text. -->

## Overview

<!-- TODO: overview text. Draft: three tasks on a Stretch (pick up an object and hold it; put the cube / apple / can into a box; put one coloured cup into another). A person may stand at the table and reach in; the robot draws its arm back only when the hand is near the gripper. -->

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## Real-Robot Data

<!-- TODO: text. Draft: Meta Quest (WebXR) teleop + recorder for the Stretch, about 560 real demonstrations across the three tasks, part of them with a person interfering. Final count TBD. -->

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo.

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_teleop_sbs.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Collecting a demonstration by teleoperating the Stretch. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt.

## Digital Twin

<!-- TODO: text. Draft: the lab rebuilt in Isaac Sim to look like the real one (table, objects, clutter near the objects, lighting), scripted demonstrations that copy how I teleoperate (steering arcs, slow arm, head tracking), and simulated people who move and reach toward the objects. -->

Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem.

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

Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur.

<!-- TODO: scripted demo / simulated-person clip, if you want one here. -->

## Policy

<!-- TODO: text. Draft: pi0.5 fine-tuned with LoRA on head + wrist cameras and robot state, 8-D action (base, lift, extension, wrist, head, gripper), action chunks at 10 Hz, trained on H100s. Add the training details you want public. -->

Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur.

At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident.

## Results

<!-- TODO: 2-4 sentences on how the policy did on the real robot. -->

Similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio.

### Working Around People

Nam libero tempore, cum soluta nobis est eligendi optio cumque nihil impedit quo minus id quod maxime placeat facere possimus, omnis voluptas assumenda est.

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_safety_clutter_sbs.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Putting the cube in the box on a cluttered table while I reach in. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

### Cup Stacking

Temporibus autem quibusdam et aut officiis debitis aut rerum necessitatibus saepe eveniet ut et voluptates repudiandae sint et molestiae non recusandae.

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_reg_sbs.mp4" type="video/mp4">
  </video>
  <!-- TODO: caption detail (which cup goes where) -->
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Cup stacking while I reach in and move objects around the table. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

<details style="margin: 10px 0 20px;">
<summary style="cursor: pointer; color: #555; font-size: 0.92em;">Show more cup-stacking runs (3)</summary>

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_stack1_sbs.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Putting the orange cup into the blue cup. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_stack2_sbs.mp4" type="video/mp4">
  </video>
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Putting the green cup onto the stack. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>

<div style="text-align: center; margin: 20px 0;">
  <video class="img-responsive img-centered" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
    <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_lucky_sbs.mp4" type="video/mp4">
  </video>
  <!-- TODO: caption detail (which cup goes where) -->
  <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Another cup-stacking run with me reaching into the workspace. Left: third-person view. Right: the robot's head and wrist cameras, synced to the same moment.</p>
</div>
</details>

### Sim vs. Real

<!-- TODO: sim-vs-real side-by-side video. Save as img/portfolio/stretch_hri_sim_vs_real.mp4 and swap in a <video> block like the ones above. -->
<div style="text-align: center; margin: 20px 0; padding: 60px 20px; border: 2px dashed #ccc; border-radius: 8px; color: #999;">
  TODO: sim-vs-real side-by-side (stretch_hri_sim_vs_real.mp4)
</div>

### Success Rates

Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat.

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
