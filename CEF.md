# Introduction
This page is intended to be a proposal. It describes the technical details of implementing CEF as well as a "sales pitch" for why we should do it. This is not a tutorial on how to use it to code the GUI.

Chromium Embedded Framework, hereby abbreviated as CEF, is a library licensed under the New BSD License. CEF provides a full web browser implementation that is customizable, and can be embedded into any application.

OpenRA can benefit from using CEF because? (TODO: Finish this paragraph)

Chromium Embedded Framework Google Code website: http://code.google.com/p/chromiumembedded/
New BSD License: http://opensource.org/licenses/BSD-3-Clause

# Implementation
## What would OpenRA require CEF to be able to do?
* Render the GUI
* Render unit and building icons
* Get information like the players money, game time and power shortage
* (TODO: Write all of the stuff)

## Issues
CEF is multi threaded. (TODO: Expand on this)

## Progress
CEF has been implemented and does render itself and building icons.
Current work can be found here - https://github.com/Smilex/OpenRA/tree/CEF