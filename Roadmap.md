If you have tried VPaint, you have probably noticed that despite a few awesome features, there are still many basic features which are still missing, making VPaint quite frustrating to use. 

Good news! I am very aware of this, and all these features will be part of VPaint as soon as possible. Bad news: I'm not going to lie, "as soon as possible" is actually a long time. There are many "basic" features of existing animation software which are unfortunately much harder to implement in VPaint than in existing software, due to VPaint's pioneering technology. In a sense, new technology generally improves user experience, but unfortunately takes longer to develop.

I am currently in a one-year research position at Pixar (October 2016 - September 2017), which means that I have very little time to allocate to develop VPaint. But starting October 2017, I forecast to have more time, even possibly working full-time on VPaint for a little while.

The roadmap below is meant to give you a rough idea of where VPaint is heading, and the kind of features I'm already thinking about. But please take it with a grain of salt. I do promise to keep development going, and I do promise that eventually, VPaint will be a great open-source 2D animation app. I love it way too much to let it die. But unfortunately, I cannot promise either release dates, or specific features for a specific version. I wish my life was predictable enough to make these kind of promises. But it's not.

**Wait, hasn't this roadmap completely changed since last time I checked?**

Yep. And based on past trends (= complete failure to estimate release dates), it will probably change again soon...

## VPaint 1.7

*Expected:* April 2017
*Focus:* General Gui and import features

* [X] Export PNG as seen in current view (e.g., with outline, onion skinning, etc...)
* [ ] Preferences dialog
* [ ] Shortcuts dialog
* [ ] Auto-center selection/illustration in view (for when you get lost while panning)
* [ ] Autosave + crash recovery
* [ ] Import VEC files
* [ ] Basic SVG import, converting SVG paths to VEC edges (i.e., just enough to allow creating edge geometry in other apps)
* [ ] Basic SVG export options (e.g., export the whole sequence as individual SVGs, export edge centerline instead of edge+width contour)

## VPaint 1.8

*Expected:* August 2017  
*Focus:* Animation features

* [ ] Layers
* [ ] Improved timeline

## VPaint 1.9

*Expected:* December 2017  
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

## VPaint 1.10

*Expected:* April 2018  
*Focus:* Drawing and vector graphics features

* Edge styling (e.g., cap style, join style, dashing, arrows)
* Face styling (e.g., gradients, patterns)
* Basic shapes (e.g., rectangles, ellipses, straight lines, regular polygons, arcs)
* Text

## What's next?

Below are some cool features that I'd like to implement, eventually, but I don't have a timeline yet.

* Make "inbetween selection" generate several possibilities, and let the user cycle through them.
* Improve "inbetween selection" for multiple selection of edges
* Implement "inbetween selection" for faces
* Improve interpolation scheme
* Implement tools for user-specified trajectories
* Sound support
* Lighting/shading tools (advanced stylization of edges/faces, e.g., as in [Klaus](http://www.cartoonbrew.com/interviews/sergio-pablos-talks-about-his-stunning-hand-drawn-project-klaus-exclusive-113621.html))
* Support for Bezier curves
* Spline editor for tuning keyframes values and tangents
* Shot / Sequence / Camera management
* Storyboard management
* Groups, parent-children relationships, and scene hierarchy
* Rigging tools, similar to 3D animation packages (skeleton rig, IK, morph targets, etc.)
* Physics simulation tools (fire, water, smoke, rigid body, soft tissues)
* Particle systems
* Scripting: Python plugin API + Python interpreter integrated in VPaint
* Direct .vec raw file editing from VPaint (i.e., something similar to "XML editor" in Inkscape, or developer tools in web browsers)
* Better color picker

However, most of those are rather long term and not trivial to implement, so don't keep your hope too high regarding time of completion ;-) But stay tuned, and thanks again for your patience!