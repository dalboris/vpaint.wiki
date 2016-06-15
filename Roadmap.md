If you have tried VPaint, you have probably noticed that despite a few awesome features, there are still many basic features which are still missing, making VPaint quite frustrating to use. 

Good news! I am very aware of this, and all these features will be part of VPaint as soon as possible. Bad news: I'm not going to lie, "as soon as possible" is actually a long time. There are many "basic" features of existing animation software which are unfortunately much harder to implement in VPaint than in existing software, due to VPaint's pioneering technology. In a sense, new technology generally improves user experience, but unfortunately takes longer to develop.

Note that I am currently working full-time on VPaint until September 2016. Starting October 2016, I will work one year at Pixar Animation Studios, and therefore will have very little time to work on VPaint (only on my spare time). Starting October 2017, I have no idea where I will be and how much time I could allocate to work on VPaint.

This roadmap is only a rough approximation of where VPaint is heading. I do promise to keep development going, and I do promise that eventually, VPaint will be a great open-source 2D animation app (because I love this art form, because I support open-source software, and because I believe I have what it takes to do it). But unfortunately, I cannot promise release dates because of so many unknowns.

**Wait, hasn't this roadmap completely changed since last time I checked?**

Yes. Between VPaint 1.6 and VPaint 1.7, I had initially planned to rewrite from scratch a significant part of the source code of VPaint, which is a daunting task but a necessary evil to get the performance and reliability required for production use. I thought this task would just take a couple of months, but I realize I was being delusional, since after 4 months of hard work (Feb-May 2016), I was only halfway through.

But I needed to move on with my research, and couldn't wait for this rewriting to be finished. Therefore, I have decided to put this rewriting on hold, and instead focus first on writing features which I absolutely need to finish my PhD work. This means that these 4 months of work will not be part of VPaint 1.7, but of some later version. And yes, it also means that the roadmap completely changed.

## VPaint 1.7

*Expected:* September 2016  
*Focus:* Various features I need to complete my PhD.

* [ ] Export PNG as seen in current view (e.g., with outline, onion skinning, etc...)
* [ ] Make "inbetween selection" generate several possibilities, and let the user cycle through them.
* [ ] Improve "inbetween selection" for multiple selection of edges
* [ ] Implement "inbetween selection" for faces
* [ ] Improve interpolation scheme
* [ ] Implement tools for user-specified trajectories
* [ ] Various bug fixes

## VPaint 1.8

*Expected:* January 2017  
*Focus:* General Gui and import features

* [ ] Preferences dialog
* [ ] Shortcuts dialog
* [ ] Auto-center selection/illustration in view (for when you get lost while panning)
* [ ] Autosave + crash recovery
* [ ] Improved onion skinning
* [ ] Import VEC files
* [ ] Basic SVG import, converting SVG paths to VEC edges (i.e., just enough to allow creating edge geometry in other apps)
* [ ] Basic SVG export options (e.g., export the whole sequence as individual SVGs, export edge centerline instead of edge+width contour)

## VPaint 1.9

*Expected:* May 2017  
*Focus:* Animation features

* [ ] Layers
* [ ] Improved timeline

## VPaint 1.10

*Expected:* September 2017  
*Focus:* Rewrite VPaint core for performance and stability

* [X] New build system
* [X] New test suite
* [X] VCurve (new adaptive-sampling curve representation for edge)
* [X] Optimized rendering engine for VCurves
* [X] OpenVac core
* [X] OpenVac key vertices
* [X] OpenVac key edges
* [ ] OpenVac key faces
* [ ] OpenVac inbetween vertices
* [ ] OpenVac inbetween edges
* [ ] OpenVac inbetween faces
* [ ] OpenVac topological operators
* [ ] Selection mechanism
* [ ] Undo mechanism
* [ ] Import/Export mechanism
* [ ] Sculpt VCurves
* [ ] 3D View

## VPaint 1.11

*Expected:* January 2018  
*Focus:* Drawing and vector graphics features

* Edge styling (e.g., cap style, join style, dashing, arrows)
* Face styling (e.g., gradients, patterns)
* Basic shapes (e.g., rectangles, ellipses, straight lines, regular polygons, arcs)
* Text

## What's next?

Below are some cool features that I'd like to implement, eventually, but I don't have a timeline yet.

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