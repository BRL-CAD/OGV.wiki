# Plan

Objective - To create and publish an MVP product of OGV

Overall Idea - This year we are planning to take a different approach. In the past years, we noticed a trend of re-writing the project again just because the technology was not viable or streamed line anymore. That is a huge problem since all the hard work done by the past contributors goes to waste, not wholly, but still, there's a lot that can be done other than rewriting the whole project. 

Solution - To end this cycle, we came up with an idea that is simply breaking down the project into modules or libraries (Which will be publically available). Now on the most basic level, a project may consist of the following things➖

- Coding Language - Javascript In our case (I won't write Programming cause I hate calling Javascript a programming language so using generic terms)
- Frontend Code (Tend to change)
- Backend Code (Tend to change)
- Business Logic (This stays the same)
    - Conversions
    - The 3D Viewer
    - Uploading a Model

Directions - 

1. Conversion Service - 
2. Model Repository - 

Common Objectives -

1. Making OGV use [**[gcv](https://github.com/BRL-CAD/brlcad/tree/main/src/libgcv)**](https://github.com/BRL-CAD/brlcad/tree/main/src/libgcv) to load more than just .g files (e.g., also upload stl, obj, and 3dm)
2. Convert them automatically behind the scenes to polygonal for web display.
3. target some specific use case like as a model repository (i.e., for downloads like grabcad) or as a conversion service (i.e., upload and be given download options)

Compliance Requirements -

- fully audit the code for STIG compliance (a series of about 200+ checks on the source code)
- OR
- owasp
- OR
- dependency-check.

---

---

---

# Design and Wireframe

…

WIP