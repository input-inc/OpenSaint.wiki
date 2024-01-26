# SolidWorks Tip 1: Fastener Sizes

As you build your robot, you will be drilling and tapping hundreds of holes. A reference that you will always want to have handy is a Tap and Clearance Drill Chart. This document will point you toward a typical chart, as well as explain how SolidWorks standard fasteners are dimensioned.

## (Reference) Tap and Clearance Drill Chart

The chart at the link provided below has proven invaluable in helping to quickly determine the proper Tap Drill or Clearance Drill to use for various fasteners indicated in the Input-Inc. CAD releases.

https://pages.mtu.edu/~suits/misc/tapsizes.html  

The author of this particular chart is not known, but all credit goes to the original author. This chart is not created or maintained by the Input-Inc. team.

A screenshot of the chart linked above is provided below for easy reference:

![](./img/sw_screenshots/swtip1_fasteners/1_tap_and_drill_chart.jpg)  


## Standard SolidWorks fastener dimensions

Fasteners will appear in the Input-Inc. CAD in a few different ways:
- standard fasteners from SolidWorks' internal fastener library
- imported geometry from a fastener vendor, such as McMaster  

For SolidWorks' standard fasteners, SolidWorks will show you the fastener diameter (in inches) as opposed to the gauge number of the fastener. The above Tap and Clearance Drill Chart is therefore also handy to aid in the conversion.

See the image below as an example:  

![](./img/sw_screenshots/swtip1_fasteners/2_sw_standard_fastener.jpg)  

The highlighted screw is indicated as a 0.138" diameter x 32 pitch fastener, 0.25" long.

Using the above Tap and Clearance Drill Chart, we can see that a fastener of 0.138" is a #6 gauge screw by looking up **0.1380** in the "**O.D**" (Outer Diameter) column:

![](./img/sw_screenshots/swtip1_fasteners/3_chart_snippet.jpg)  

Therefore, for this particular fastener, we will need a 6-32 x 0.25" long screw.
