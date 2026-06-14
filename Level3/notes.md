*Level 3*

## Relative Units 
1) %(Percent): Size relative to parent element's object(parent=100%)
2) em: relative to font size of parent(parent=1em) [ for width and stuff it takes relative to self-font size ]
3) rem: font size relative to root element (default of root is 16px == 1rem)
4) vh: relative to 1% viewport(browser) height
5) vw: realtive to 1% viewport width

## Properties
1) position: how element position in document 
    - static: default (top right bottom left z-index have no effect)
    - relative: element relative to itself (default) (all above would work)
    - absolute: relative to closest non-static ancestor (element removes from document flow)
    - fixed: positioned relative to browser (element removes from documnet flow) (will be fixed when scrolled down or up)
    - sticky: sticks after it scrolls to right position
2) z-index :decides stack level, overlap elements, larger z-index cover smaller z-index element
3) background-image: set background image syntax:url("image reference")
4) background-size: sets size of background image
    - cover: no empty space in the box compeletly fit
    - contain: fit and image completely visibe and repeats also
    - auto: fits as much possible(default)