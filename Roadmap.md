If you have tried VPaint, you may have noticed that despite a very exciting set of ground-breaking features, it is mostly frustrating to use because of its lack of some basic features commonly found in other editors, that you would expect in VPaint as well.

But no worries, all these features are coming soon! :-) To give you some idea of where it's going, below is a one-year-long roadmap of what features are planned for upcoming versions of VPaint, as well as expected completion date. Do not take it too literally though: it's not a hard schedule, but rather a general guidance to keep me (and my fellow contributors!) motivated with some concrete objectives and directions.

## VPaint 1.6 

*Expected:* January 2016  
*Focus:* Most critical "not too long to implement" missing features for general usefulness/usability 

* [ ] Scale and rotate selection
* [ ] Import VEC files
* [ ] Basic SVG import, converting SVG paths to VEC edges (i.e., just enough to allow creating edge geometry in other apps)
* [ ] Basic SVG export options (e.g., export the whole sequence as individual SVGs, export edge centerline instead of edge+width contour)
* [x] Import JPG/PNG images as background images (i.e., to allow using VPaint for inking/cleanup/vectorizing existing animations)
* [ ] Ask "Do you want to save?" before discarding unsaved work
* [ ] Autosave + crash recovery
* [ ] Preferences dialog
* [ ] Shortcuts dialog
* [ ] Auto-center selection/illustration in view (for when you get lost while panning)

## VPaint 1.7

*Expected:* February 2016  
*Focus:* Improve behaviour, stability, and modularity of VPaint core  

This version will not add any top-priority feature, but is required to reduce overall development time, increase VPaint stability, and make it easier for other apps to integrate VPaint core technology. Technical details below are given for completeness, you can skip to VPaint 1.8 if the first line scares you ;-) 

* Rewrite "VectorAnimationComplex" as "OpenVAC" (no Qt dependency; no OpenGL dependency; no VPaint-Gui dependency; use smart pointers) 
* Separate highlighting, selection, triangulation, picking, and I/O logic from OpenVAC topology core
* Add "shrink" topological operator
* Add inbetween cells topolological operators
* Improve behaviour of key cells topological operators w.r.t. incident inbetween cells (i.e., be as non-destructive as possible)

## VPaint 1.8

*Expected:* March 2016  
*Focus:* Animation features

* Layers
* Improved timeline
* Improved onion skinning

## VPaint 1.9

*Expected:* May 2016  
*Focus:* Drawing and vector graphics features

* Edge styling (e.g., cap style, join style, dashing, arrows)
* Face styling (e.g., gradients, patterns)
* Basic shapes (e.g., rectangles, ellipses, straight lines, regular polygons, arcs)
* Text

## VPaint 1.10

*Expected:* August 2016  
*Focus:* Very useful but hard to implement features

* Improve paint bucket (propagation of color across multiple frames)
* Improve automatic inbetweening

## VPaint 1.11, 1.12, 1.13, etc.

*Expected:* 2016-2017  
*Focus:* Improve features, performance, stability, and add other useful features to be determined (depending on VPaint usage and user requests)

## VPaint 2.0

*Expected:* 2017  
*Focus:* Final polish

## What's next?

Below are some cool features that I'd like to see implemented, eventually, but most likely for version later than VPaint 2.0:

* Sound support
* Lighting/shading tools (advanced stylization of edges/faces, e.g., as in [Klaus](http://www.cartoonbrew.com/interviews/sergio-pablos-talks-about-his-stunning-hand-drawn-project-klaus-exclusive-113621.html))
* Support for Bezier curves
* Spline editor for tuning keyframes values and tangents
* Shot / Sequence / Camera management
* Groups, parent-children relationships, and scene hierarchy
* Rigging tools, similar to 3D animation packages (skeleton rig, IK, morph targets, etc.)
* Physics simulation tools (fire, water, smoke, rigid body, soft tissues)
* Particle systems
* Scripting: Python plugin API + Python interpreter integrated in VPaint
* Direct .vec raw file editing from VPaint (i.e., something similar to "XML editor" in Inkscape, or developer tools in web browsers)
* Better color picker

However, most of those are rather long term and not trivial to implement, so don't keep your hope too high regarding time of completion ;-) But anyway: stay tuned!