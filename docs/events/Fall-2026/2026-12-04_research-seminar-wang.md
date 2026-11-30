---
title: "CS/IT Research Seminar: Isaac Wang — Follow the North STAR: Localization from a Single Image"
date: 2026-10-21                 # when it was announced
event:
  start: 2026-12-04 11:25        # local time in feeds.timezone
  end: 2026-12-04 12:25
  location: 243 King Hall
  status: confirmed              # tentative | confirmed | cancelled
---

Join the JMU CS/IT Research Seminar with **Isaac Wang**.

## Details

- Friday, Dec. 4
- 11:25 am to 12:25 pm
- 243 King Hall

## Abstract

Say I gave you a picture taken in your room. Could you figure out where the camera was when that picture was taken? You probably could, by recognizing your desk, a window, or a poster on the wall, and then working backwards to figure out where you'd need to stand. Getting a computer to answer that same question is called visual localization, and it's how robots and virtual reality headsets know where they are in a room they've seen before. The problem? Accurate localization methods typically store images of your space or struggle to scale to large scenes.

This talk introduces STAR, a new approach that recovers a camera's pose through scene landmark detection. STAR uses a neural network to detect scene landmarks: fixed points in a scene, like the corner of your desk or a unique spot on the wall. By matching the points in the photo with the known points in the scene, STAR can estimate the camera's position and orientation. The challenge is accurately detecting thousands of landmarks at once. STAR's key idea is to look at every part of the image and ask: which landmark is this, and where is it? Overall, STAR can map a new scene in minutes, localize a photo in milliseconds, and scale to thousands of landmarks, all without storing a single image. Come learn how computers can localize with STAR!

More talks: [JMU CS/IT Research Talks](https://w3.cs.jmu.edu/research-talks/)
