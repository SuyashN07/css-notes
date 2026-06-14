***FlexBox (Flexible Box Layout)***
![Flex Model](image.png)

**display:flex -> sets that now flexbox would be used**

1) Flexbox Direction: how items placed inside the flex container along axis, direction used for container
    - row: default
    - row-reverse: right to left (1 to 5 from right)
    - column: top to bottom
    - column-reverse: bottom to top

## Flex Properties for Flex Container

1) justify-content: alignment along main axis
    - flex-start: start of main axis
    - flex-end: end of main axis
    - center: center of main axis
    - space-evenly: even space to all borders
    - space-between: all space in btw elements
    - space-around: equal space both sides

2) flex-warp: 
    - nowarp
    - warp
    - warp-reverse

3) align-items: alignment across cross axis

4) align-content: alignment of space between and around content along cross axis

## Flex Properties for Flex Item

1) align-self: align individual along cross axis

2) flex-grow: flex-item grow relative to rest of flex-items if space available

3) flex-shrink: flex-item shrink relative to rest of space available

***Media Queries***
Helps create responsive websites according to different devices

Ex:- @media(width:600px) {
    div {
        background-color: red;
    }
}

@media(min-width:600px) and (max-width:900px) {
    div {
        background-color: green;
    }
}
@media(max-width:600px) {
    div {
        background-color: blue;
    }
}