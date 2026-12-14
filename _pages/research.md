---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---
## **Identifying Sites on the Martian Surface with Microfossil Preservation Potential**
------
**Program**: Individualized Study Program, University of Maryland, Baltimore County  
**Course**: INDS 490 Capstone, Fall 2026  
**Supervised by**: Dr. Stephen Freeland, Dr. Dillon Mahmoudi, Professor Eric Brown


### Abstract
Mars likely hosted environments capable of supporting life at some point in its history, including standing water, hydrothermal systems, and fine-grained sediments, but where evidence of that life would actually be preserved and detectable on the Martian surface today is still a topic of research. A lot of the existing research approaches this question through biosignatures in a broader sense, which can include anything from organic molecules and isotopic ratios to atmospheric gases and fossil structures, and many of these can also be produced by abiotic processes. For my project, I narrowed this focus to microfossils specifically. This was a methodological choice and not just a way of making the project smaller, since microfossils are preserved in specific rock types that can be identified and mapped using orbital data, which is not really possible for something like an atmospheric signal. At the same time, the history of microfossil research on Earth, where several structures originally identified as fossils were later argued to be abiotic, shows why any site identified in this project should be treated as having preservation potential and not as evidence that life was actually there.

For this project, I used R to screen a catalog of ancient Martian lake basins and pick out a smaller number of craters to look at more closely, with Jezero Crater, the Perseverance landing site, included as a reference site since it is already one of the most well-studied places on Mars. For each of the selected craters, I then built a weighted suitability model in ArcGIS Pro, combining several surface characteristics that connect back to microfossil preservation, including terrain, grain size, mineralogy, and signs of past water, into one map showing where preservation potential is highest within each crater. The point of this last step was to compare the craters to each other and also to narrow down specific areas inside each crater where a future lander or sample collection mission would be most likely to find rock that could hold microfossils.

These maps cannot show that microfossils exist on Mars, and that was never the goal of this project. What they do provide is a method, based on publicly available orbital data and clear criteria, for narrowing down where future missions should focus their search. Since the same approach can be applied to other sites, it does not have to stay limited to one landing site. Overall, this project shows that combining planetary geology, research on how microfossils are preserved, and GIS mapping can take a really broad question about where life on Mars might be preserved and turn it into something that can actually be mapped and compared across sites. 

### Study sites

- **Jezero Crater**
- **Holden Crater**
- **Gale Crater**
- **Gusev Crater**

[Read my research paper (PDF)]({{ '/files/capstone-paper.pdf' | relative_url }}){: .btn .btn--primary target="_blank"}

<div style="position: relative; width: 100%; height: 85vh; margin-top: 1em;">
  <iframe src="{{ '/files/capstone-paper.pdf' | relative_url }}#view=FitH"
          style="width: 100%; height: 100%; border: 1px solid #ddd;"
          title="Capstone paper: Identifying Sites on the Martian Surface with Microfossil Preservation Potential">
  </iframe>
</div>

### Presentations

- INDS 490 Capstone Presentation, UMBC, December 4 2026
- GES Department Graduate Lightning Talk, December 9 2026

## ## **[Mission to Europa](https://urcad.umbc.edu/archives/urcad-2026/presenters-2026/abstracts-2006/#dominesey){: target="_blank"}**
------
**Program**: Individualized Study Program, University of Maryland, Baltimore County  
**Course**: INDS 490 Capstone, Fall 2026  
**Supervised by**: Dr. Stephen Freeland, Dr. Sean Brown, Professor Steven McAlpine

### Abstract
Across the country, NASA and other educational institutions have been deeply involved in creating simulated missions to other worlds within the solar system in order to bring complex, real science into the classroom. UMBC’s Individualized Study department has created one such project, Mission to Europa, a role-playing game (RPG) designed to immerse students in the scientific processes of search for life elsewhere in the universe.

In this game, students assume the roles of astrobiologists aboard a spaceship bound for Europa, one of Jupiter’s icy moons. As a team, they interpret datasets collected from samples, identify ideal landing sites, and evaluate whether the evidence supports biological activity or not. The gameplay takes place within seven structured sessions, beginning with training on biosignature detection, followed by a high-stakes boots-on-the-ground simulation to collect their samples and make it back to the ship safely.

This project focuses the process of the game design and development of Mission to Europa. It analyzes how specific scientific content, such as spectroscopy, biosignature detection, and planetary science, was translated into playable game mechanics. Particular attention is paid to balancing scientific accuracy with accessibility, designing meaningful but realistic uncertainty into mock datasets and aligning gameplay with intellectual goals.

### Presentations

- Undergraduate Research and Creative Achievement Day (URCAD), UMBC, April 22 2026

[View my URCAD poster]({{ '/files/FINAL_URCAD_poster.png' | relative_url }}){: .btn .btn--primary target="_blank"}

<figure style="margin-top: 1em;">
  <a href="{{ '/files/FINAL_URCAD_poster.png' | relative_url }}" target="_blank">
    <img src="{{ '/files/FINAL_URCAD_poster.png' | relative_url }}"
         alt="URCAD 2026 poster: Mission to Europa"
         style="width: 100%; border: 1px solid #ddd;">
  </a>
  <figcaption>Mission to Europa poster, URCAD 2026</figcaption>
</figure>


