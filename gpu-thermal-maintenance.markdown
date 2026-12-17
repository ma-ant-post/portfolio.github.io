---
layout: single
title: Graphics Card Thermal Paste and Pad Replacement
permalink: /projects/gpu-thermal-maintenance/
---

[Background](#background) | [Approach](#approach) | [Results](#results) | [Next Steps](#next-steps)

[← Back to My Projects]({{ '/projects/' | relative_url }})

**Project Type:** Personal Hardware Maintenance Project

**Focus:** GPU Maintenance, Temperature Monitoring, and Performance Improvement

## Background

After owning my graphics card for a longer time, I had read online that replacing the thermal paste and thermal pads can be useful maintenance. Over time, the factory-applied material can dry out and become less effective, which can lead to higher temperatures under load.

Since I had already been working with PC hardware and had built my own systems before, I wanted to try this myself and see whether it would make a real difference. Rather than guessing, I decided to log the temperatures before making any changes so I could compare the results afterward.

## Approach

Before opening the graphics card, I monitored its temperature under load. At around 85–95% load, the GPU was reaching about **85°C**. That gave me a clear baseline to compare against once the maintenance was complete.

I then carefully disassembled the graphics card, cleaned off the old thermal paste, replaced the thermal pads, and reapplied fresh thermal paste before putting the card back together.

<figure class="project-figure project-figure--float">
  <img src="{{ '/assets/images/projects/GPU_Thermal_Maintenance.jpg' | relative_url }}"
       alt="Graphics card disassembled during thermal paste and thermal pad replacement"
       loading="lazy">
  <figcaption>The graphics card during disassembly. The photo shows the original paste and pads, including how dry the factory thermal paste had become.</figcaption>
</figure>

One of the interesting parts of the process was seeing how dry the original thermal paste was. That helped confirm that the maintenance was worth doing and gave me a better understanding of why the temperatures had likely increased over time.

This project was a good reminder that hardware maintenance is not only about fixing something once it fails. In some cases, it can also help improve performance and thermal behavior before a larger problem develops.

<div class="project-clear"></div>

## Results

After reapplying the thermal paste and replacing the thermal pads, I tested the card again under the same approximate load conditions.

At around **85–95% load**, the temperature dropped from about **85°C** to about **69°C**.

| Test Condition | Before Maintenance | After Maintenance |
|:---|:---|:---|
| GPU Load | 85–95% | 85–95% |
| Temperature | 85°C | 69°C |

That temperature improvement showed a clear difference and confirmed that the maintenance had been effective. It was satisfying to see that the work was not just theoretical, but measurable.

This project also gave me more confidence in handling hardware at a deeper level. It was one thing to install and use a graphics card, but taking it apart, maintaining it, and testing the result afterward gave me a better understanding of how cooling performance changes over time.

## Next Steps

In the future, I would continue monitoring temperatures over time and use the same approach whenever I suspect a cooling issue. This project also reinforced the value of recording a baseline before making changes, since that makes it much easier to tell whether the work actually improved anything.

More broadly, this project reflects how I like to approach technology: learn from research, try it carefully myself, and then measure the outcome rather than relying only on assumptions.