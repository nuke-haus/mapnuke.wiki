I'm mostly using this page to keep track of my todo list and other stuff.


***

# TODO

## General map art logic

* Revisit road algorithm and have it connect roads at the province marker position (maybe?)

## Parameters to expose to art styles

* Shoreline thickness min and max (for rivers and for seas) ✅
* River thickness min and max ✅
* Road thickness min and max ✅
* Province size (need to ensure there's a min and max value enforced for this) ✅
* Minimum gap length for mountain passes ✅
* Should centerpiece remove nearby sprite placement points 

## Changes to make to art styles

* Delete deep sea category and roll it into sea ✅

# CHANGELIST

* New art style: Parchment (credit to Isitaris for this addition)
* Clean up connection generation algorithms
* Exposed several art generation parameters to custom art styles
* Slightly reduced province size randomness in default art style
* Fixed "place at least one" option for map art behaving incorrectly
* Added more shaders for texture-based materials
* Rivers now have proper outlining
* Fixed case where some provinces fail to regenerate properly
