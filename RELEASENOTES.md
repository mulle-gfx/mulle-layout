### 0.1.2




* document adding mulle-layout as a CMake subproject via FetchContent
* refresh install instructions with ``MULLE_SDK_PATH`,` download links and cmake layout
* clarify API reference for `CGRectDivide` edge handling, content-mode transform non-uniform scaling, and remaining row content rect



* Document manual incremental row/column layout with a C usage example
* Note mulle-layout is a component of mulle-gfx, usually not added individually
* Replace the cmake FetchContent guide with mulle-sde and clib instructions
* Simplify the standalone cmake install commands


* `MulleLayoutGetRemainingRowContentRect` now bases the remaining row content rect on the current row instead of the original layout rect, so wrapped rows no longer overlap rows that were already placed
* `CGAffineTransformMakeWithContentMode` computes the source-origin offset correctly for rotations combined with non-uniform scale, keeping the source point aligned with the placed rect after rotation

### 0.1.1

Various small improvements

## 0.1.0




feature: add grid hit-testing and vertical layout support

* new grid hit-test API (MulleGridGetPositionAtPoint / MulleGridGetIndexAtPoint) to locate the grid cell at a coordinate
* new vertical layout mode (MulleLayoutInitVertical) that fills columns top-to-bottom
* new MulleLayoutGetUsedRect / MulleLayoutGetUsedSize helpers returning the bounding box of placed items
* layout geometry and corner/edge insets now use CGFloat instead of float
* edge and corner insets now validate against NaN and sanitize away -0.0 values
* fix CGRectAlignLeft assigning the y offset to the x axis


### 0.0.2

Various small improvements
