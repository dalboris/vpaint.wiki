If you have tried VPaint, you have probably noticed that despite a few awesome features, there are many basic features which are still missing, and therefore VPaint is quite frustrating to use... 

But no worries, all these features should be part of VPaint as soon as possible! 

Though, I'm not going to lie: "as soon as possible" is actually a long time. Between VPaint 1.6 and VPaint 1.7, I have decided to rewrite from scratch a significant part of the source code of VPaint, which is a daunting task but a necessary evil to get the performance and reliability required for production use.

I *think* this task can be finished by August 2016. But unfortunately, it is very hard to estimate, and let's be honest, so far I have miserably failed to do correct release date estimations...

Therefore, the roadmap below is only a "best case" scenario. I do promise to keep development going, and promise to release one of the best open-source 2D animation app, because I love this art form, I believe in open-source software, and I believe I have the skills and dedication to make it happen. But unfortunately, I cannot promise a release date, and great software takes time to develop.

I am currently working full-time on VPaint until September 2016. Starting October 2016, I will work one year at Pixar Animation Studios, and therefore will have very little time to work on VPaint (only on my spare time). Starting October 2017, I have no idea where I will be and how much time I could allocate to VPaint.

## VPaint 1.7

*Expected:* August 2016  
*Focus:* Rewrite VPaint backend to improve performance, reliability, scalability, and maintainability.

No new features. This is "just" a requirement to make all the rest happen :-)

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

*Expected:* August 2017  
*Focus:* Animation features and import features

* Layers
* Improved timeline


## VPaint 1.10

*Expected:* January 2018  
*Focus:* Drawing and vector graphics features

* Edge styling (e.g., cap style, join style, dashing, arrows)
* Face styling (e.g., gradients, patterns)
* Basic shapes (e.g., rectangles, ellipses, straight lines, regular polygons, arcs)
* Text

## VPaint 1.11

*Expected:* August 2018  
*Focus:* Very useful but hard to implement features

* Improve paint bucket (propagation of color across multiple frames)
* Improve automatic inbetweening

## What's next?

Below are some cool features that I'd like to implement, eventually:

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