---
layout: post
modal-id: 9
date: 2026-12-01
featured: true
title: Human-Aware Mobile Manipulation
subtitle: A pi0.5 vision-language-action policy on a Hello Robot Stretch
img: stretch_hri_thumbnail.gif
hero: stretch_hri_safety_me_stacked.mp4
alt: Stretch robot working while a person reaches into the workspace
project-date: Dec 2026
description: "Vision-language-action policy (pi0.5) on a Hello Robot Stretch, trained on real teleop plus a digital twin of the lab, for tasks with a person reaching into the workspace."
tags:
  - VLA / pi0.5
  - Isaac Sim
  - Sim-to-Real
  - HRI
  - Teleoperation
  - Python
# TODO: replace "#" with the GitHub repo URL
github: "#"
---

## Overview

This project is the real-robot side of a larger system for training home robots that work safely around people. On a Hello Robot Stretch 3, I built the pipeline that takes a vision-language-action policy (pi0.5) from simulation to the real world. The robot drives to a workspace and carries out manipulation tasks from a text prompt while a person shares the space with it and reaches in. The catch is that safety can't just mean stopping. If the robot freezes every time a hand appears, it never finishes anything, and correcting its actions on the fly tends to break the task. So the policy itself has to learn the right reaction: notice when a person gets close to its gripper, pull back, wait, and carry on, with an emergency-stop layer kept only as a last line of defence.

To teach that behaviour I built a VR teleoperation system on a Meta Quest 3 and recorded 210 demonstrations on the real robot, about 70 for each of the three tasks, showing the robot how to yield and resume. To scale beyond what can be collected by hand, I rebuilt our lab as a digital twin in Isaac Sim. There, simulated people interrupt the robot at every stage of a task, and a scripted expert reacts the way I do, moving with the real robot's measured joint delays. That generated 900 more interaction demonstrations, 300 for each task, with zero robot-person contacts.

This work is part of HriLab: A Unified System for Safe and Intention-Aware In-Door Human–Robot Interaction, and builds on pi0.5 and openpi from Physical Intelligence.

## Real-Robot Data

<div class="clearfix">
<figure class="float-right float-figure">
  <video autoplay loop muted playsinline>
    <source src="{{ site.url }}/img/portfolio/stretch_hri_teleop_pip.mp4" type="video/mp4">
  </video>
  <figcaption>Collecting a demonstration in VR. Inset: the robot's head and wrist cameras, synced to the same moment.</figcaption>
</figure>

<p>I collect demonstrations by teleoperating the Stretch through a Meta Quest 3 headset. Nothing is installed on the headset: it opens a web page that streams the controller poses to the robot and shows the robot's head and wrist cameras in front of me, so I see exactly what the policy will see. The left thumbstick drives the base, the trigger closes the gripper, and the robot's head turns with mine. For the arm, I hold a grip button and the gripper follows my hand: moving my hand forward extends the arm, raising it lifts the arm, and turning the controller turns the wrist. Letting go freezes the arm in place, so I can reposition without moving the robot.</p>

<p>Every tenth of a second the recorder saves both camera images, the robot's joint readings and the exact commands I sent, in the same format the policy is trained on. I recorded 210 demonstrations, about 70 for each of the three tasks, across cluttered workspaces with distractor objects, in daylight and evening light. In many of them, a person stands in the workspace and reaches in. In those I show the robot the behaviour I want it to learn: when a hand comes toward the gripper I pull the arm back, wait for it to leave, and carry on with the task.</p>
</div>

## Digital Twin

Real demonstrations with people are slow to collect, so I built a digital twin of our lab in Isaac Sim to generate many more. Starting from a model of the lab, I matched it to the real robot's camera images: the same table, the same objects, clutter placed around them, and both daylight and evening lighting. The goal was for a simulated demonstration to look, from the robot's own cameras, like one recorded in the real room.

<div style="text-align: center; margin: 20px 0;">
  <img src="{{ site.url }}/img/portfolio/stretch_hri_sim_env1.jpg" class="img-responsive img-centered" alt="Digital twin of the lab in Isaac Sim" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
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
<p style="text-align: center; margin-top: -8px; font-size: 0.9em; color: #666;">The lab rebuilt in Isaac Sim. The table, objects and clutter from several angles.</p>

Matching the look of the lab is only the first step. The simulated robot also has to move like the real one, so the scripted expert drives the Stretch the way I do when I'm teleoperating it. It steers in smooth arcs, moves the arm slowly, and keeps the head camera pointed at the object, looking around for it if it slips out of view. The real joints also don't respond instantly. I measured how long each one lags behind its commands, about half a second for the base and a few tenths of a second for the arm, and gave the simulated joints the same delays. That way the policy only learns timing the real robot can actually keep up with.

<div style="display: flex; gap: 16px; margin: 20px auto; flex-wrap: wrap; justify-content: center; align-items: flex-start;">
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
      <source src="{{ site.url }}/img/portfolio/stretch_hri_sim_cup_into_cup.mp4" type="video/mp4">
    </video>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">"Put the blue cup into the green cup."</p>
  </div>
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
      <source src="{{ site.url }}/img/portfolio/stretch_hri_sim_can_into_box.mp4" type="video/mp4">
    </video>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">"Put the can into the box."</p>
  </div>
</div>
<p style="text-align: center; margin-top: -8px; font-size: 0.9em; color: #666;">Scripted expert demonstrations in the digital twin. A simulated person reaches in, and the arm pulls back before finishing the task.</p>

The most important part of the twin is the people in it. Simulated people stand in the workspace, shift their weight, gesture, and interrupt the robot at different stages of a task. They might put a hand on the object just as the gripper arrives, reach into the arm's path while it's carrying something, or cover the spot where it's about to set the object down, and they step to a new position between interruptions. The expert reacts the same way I do on the real robot. It only pulls back when a hand is actually near the gripper, waits for the hand to leave, and then picks up where it left off. Every demonstration is checked automatically and thrown out if the robot touches the person, gets too close, or knocks anything over. In total the twin produced 900 demonstrations, 300 for each of the three tasks.

## System Architecture

<div style="text-align: center; margin: 20px 0;">
  <img src="{{ site.url }}/img/portfolio/stretch_hri_architecture.png" class="img-responsive img-centered" alt="System overview: collect demonstrations, train one policy, deploy on the robot" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.10);">
  <p style="margin-top: 10px; font-size: 0.9em; color: #666;"><strong>Figure 1.</strong> Overview of the system. Real VR demonstrations and digital-twin demonstrations with simulated people train a single vision-language-action policy, which runs on the Stretch alongside a depth-camera safety guard. The strip along the bottom shows the behaviour the robot learns when a person enters its workspace.</p>
</div>

**Collect.** Demonstrations come from two sources. On the real robot, I teleoperate the Stretch through a Meta Quest headset with the arm following my hand, and record the cameras, the joint readings and the exact commands I send. Many of these demonstrations include a person reaching into the workspace, where I show the robot how to pull back, wait and carry on. In the digital twin, simulated people interrupt the robot at every stage of a task, and a scripted expert reacts the way I do while moving with the real robot's measured joint delays. Every simulated demonstration is checked automatically for contact before it is kept.

**Train.** Both sources share one format, which pairs the head and wrist camera images, the robot's state and the task sentence with the commands that were sent. The policy is π0.5. A vision-language backbone reads the scene and the instruction, and an action expert turns that into the next stretch of motion. I fine-tune it with LoRA from the public π0.5 weights on a single GPU. Because the demonstrations show the robot backing off and continuing whenever a hand comes near, the policy learns yielding as part of the task itself, and nothing in it is hand-coded to stop.

**Deploy.** On the robot, a GPU server predicts the next stretch of motion in a fraction of a second, and the robot keeps asking for a fresh plan as it moves. That is what lets it replan after a person moves things or steps away. A depth safety guard runs alongside it. YOLO finds the person in the camera images, and a control-barrier-function QP overrides the command when a hand gets too close to the gripper. The learned policy handles everyday interaction, and the guard is there for the moments it doesn't.

## Results

I evaluated the policy on the real Stretch with a person sharing the workspace and reaching in during the task. Each trial starts with the robot away from the table, and counts as a success when the robot completes the task without contact.

<div style="overflow-x: auto; margin: 24px 0;">
<table style="border-collapse: collapse; margin: 0 auto; font-size: 1em; min-width: 440px;">
  <thead>
    <tr style="background: #2c3e50; color: #fff;">
      <th style="text-align: left; padding: 12px 28px;">Task</th>
      <th style="text-align: left; padding: 12px 28px;">Object</th>
      <th style="text-align: center; padding: 12px 28px;">Successes</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #e3e8ec;">
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Put into box</td>
      <td style="text-align: left; padding: 12px 28px;">Apple</td>
      <td style="text-align: center; padding: 12px 28px;">7 / 10</td>
    </tr>
    <tr style="border-bottom: 1px solid #e3e8ec;">
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Put into box</td>
      <td style="text-align: left; padding: 12px 28px;">Can</td>
      <td style="text-align: center; padding: 12px 28px;">8 / 10</td>
    </tr>
    <tr style="border-bottom: 1px solid #e3e8ec;">
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Put into box</td>
      <td style="text-align: left; padding: 12px 28px;">Rubik's cube</td>
      <td style="text-align: center; padding: 12px 28px;">9 / 10</td>
    </tr>
    <tr>
      <td style="text-align: left; padding: 12px 28px; font-weight: 700;">Cup stacking</td>
      <td style="text-align: left; padding: 12px 28px;">Coloured cups</td>
      <td style="text-align: center; padding: 12px 28px;">9 / 10</td>
    </tr>
  </tbody>
</table>
</div>

Across these trials the robot behaved the way it was taught. When a hand came near the gripper it pulled back, waited for the person to move away, and then replanned and finished the task. When nobody was in the way, it went straight to the object.

<div style="display: flex; gap: 16px; margin: 20px auto; flex-wrap: wrap; justify-content: center; align-items: flex-start;">
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <div style="position: relative;">
      <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
        <source src="{{ site.url }}/img/portfolio/stretch_hri_safety_clutter_pip.mp4" type="video/mp4">
      </video>
      <span style="position: absolute; left: 8px; bottom: 8px; padding: 3px 8px; border-radius: 5px; background: rgba(0,0,0,0.6); color: #fff; font-size: 0.72em; line-height: 1.3; white-space: nowrap; text-align: left; pointer-events: none;">"Put the cube into the box."</span>
    </div>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Putting the cube in the box on a cluttered table while I reach in.</p>
  </div>
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <div style="position: relative;">
      <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
        <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_reg_pip.mp4" type="video/mp4">
      </video>
      <span style="position: absolute; left: 8px; bottom: 8px; padding: 3px 8px; border-radius: 5px; background: rgba(0,0,0,0.6); color: #fff; font-size: 0.72em; line-height: 1.3; white-space: nowrap; text-align: left; pointer-events: none;">"Stack the green cup onto the blue cup."</span>
    </div>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Cup stacking while I reach in and move objects around the table.</p>
  </div>
</div>
<p style="text-align: center; margin-top: -8px; font-size: 0.9em; color: #666;">Inset in each: the robot's head and wrist cameras, synced to the same moment.</p>

<details style="margin: 10px 0 20px;">
<summary style="cursor: pointer; color: #555; font-size: 0.92em;">Show more cup-stacking runs (3)</summary>

<div style="display: flex; gap: 16px; margin: 20px auto; flex-wrap: wrap; justify-content: center; align-items: flex-start;">
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
      <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_stack1_pip.mp4" type="video/mp4">
    </video>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Orange cup into the blue cup.</p>
  </div>
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
      <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_stack2_pip.mp4" type="video/mp4">
    </video>
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Green cup onto the stack.</p>
  </div>
  <div style="flex: 0 1 calc(50% - 8px); min-width: 280px; text-align: center;">
    <video class="img-responsive" autoplay loop muted playsinline style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.12);">
      <source src="{{ site.url }}/img/portfolio/stretch_hri_cup_lucky_pip.mp4" type="video/mp4">
    </video>
    <!-- TODO: caption detail (which cup goes where) -->
    <p style="margin-top: 8px; font-size: 0.9em; color: #666;">Another run with me reaching in.</p>
  </div>
</div>
<p style="text-align: center; margin-top: -8px; font-size: 0.9em; color: #666;">Inset in each: the robot's head and wrist cameras, synced to the same moment.</p>
</details>
