In CoralScrollCore are a few functions that can be used to improve the functionality in your use case.

### getCurrentSliderStates()

This function will return the current state of the slider and slides. You will get an object with the following data
``` js
{
  allSlideWidths // Slide widths (with gap).
  currentSlidePositions  // Current slide positions,
  activeSlide // Index of active slide,
  isSlideTheSecondLastSlide // Is the active slide the second to last slide,
  isSlideTheLastSlide // Is the active slide the last slide,
}
```
 
Example: 
``` js
const coral = new CoralScrollCore(coralScrollElement)

coral.getCurrentSliderStates()
```

### handlePreviousSlide()

This function will set the previous slide active. No need to pass a new active slide index.

Example: 
``` js
const coral = new CoralScrollCore(coralScrollElement)

coral.handlePreviousSlide()
```

### handleNextSlide()

This function will set the next slide active. No need to pass a new active slide index.

Example: 
``` js
const coral = new CoralScrollCore(coralScrollElement)

coral.handleNextSlide()
```


### setActiveSlide(slideIndex)

This function will set the passed-in slide Index as active slide (The slider starts counting from 0).

Example: 
``` js
const coral = new CoralScrollCore(coralScrollElement)

coral.setActiveSlide(1)
```

### setActiveSlideWithoutScroll(slideIndex)

This function will set the passed-in slide Index as active slide. This will be done without the scrolling animation. This works perfectly for setting a slide active inside a modal (The slider starts counting from 0).

Example: 
``` js
const coral = new CoralScrollCore(coralScrollElement)

coral.setActiveSlideWithoutScroll(1)
```


