***Animations in CSS***

## Transitions
define transition state between two states of element (normal to active)

1) transition-property: property to take into transition (font-size,width,etc)
2) transition-duration: 2s/4ms/...
3) transition-timing-duration: ease-in/ease-out/linear/steps..
4) transition-delay: delay start transition 2s/4ms
5) transition(shorthand): property/all -> duration -> timing func -> delay 

## Transform
transformations in 2D 3D space
also applies on element inside it

1) rotate(deg)
    - rotate
    - rotateX  
    - rotateY  
    - rotateZ  
2) scale(factor)
    - scale(factor)
    - scale(X,Y)
    - scaleX(factor)
    - scaleY(factor)
3) translate(px): move around screen
    - translate(px)
    - tanslate(X,y)
    - translateX()
    - translateY()
4) skew(deg)

## Animation
smoothen transformation

template: @keyframe myName {
    from {font-size:20px}
    to {font-size: 40px}
}

template2: @keyframe myName {
    0% {}
    50% {}
    100% {}f
}

### Animation Properties

1) animation-name
2) animation-duration
3) animation-timing-function
4) animation-delay
5) animation-iteration-count: how many times
6) animation-direction: normal/reverse/alternate/alternate-reverse
7) animation(shorthand): name -> duration -> fxn -> delay -> itr -> direction 