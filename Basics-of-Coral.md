Coral has of course a few awesome features that makes the slider even more awesome.

## Core setup
Core setup in HTML using an HTML extender.
In this example we will be using the HTML extender class to create a custom element.

``` html
<coral-scroll class="coral-scroll">
  <div class="coral-scroll__grab-overlay"></div>
  <div class="coral-scroll__slider">
    <div class="slide"></div>
    <!-- end .slide -->

  </div>
  <!-- end .coral-scroll__slider -->
  
  <div class="coral-scroll__arrows">
    <button type="button" class="button arrow previous js-disabled" aria-label="Scroll to the previous slide" name="previous slide">
    </button>
    <!-- end .previous -->

    <button type="button" class="button arrow next" aria-label="Scroll to the next slide" name="next slide">
    </button>
    <!-- end .next -->

  </div>
  <!-- end .coral-scroll__arrows -->

  <div class="coral-scroll__indicator">
    <button type="button" class="dot" data-index="0" aria-label="Select slide 0" name="Select slide 0"></button>
    <!-- end .dot -->

  </div>
  <!-- end .coral-scroll__indicator -->

</coral-scroll>
<!-- end coral-scroll -->
```

### Grab overlay
One of the reasons why Coral is a perfect enhancement for the CSS scroll snap feature is the ability to "drag to scroll".
The `grab-overlay` div makes this possible. If you don't want to use the drag to scroll option you can simply remove the `grab-overlay` div.

#### Grab velocity
You can even change the grab velocity of the drag. Add the `data-grab-velocity="<new value>"` to the `coral-scroll` element to change this value. By default it's set to 100.

Example: 
``` html
<coral-scroll class="coral-scroll" data-grab-velocity="200" > 

</coral-scroll>
<!-- end coral-scroll -->
```

### Arrows
As you can see there is an option to add arrows to the slider. Notice the `coral-scroll__arrows` class div in the example. In the `coral-scroll__arrows` div are two arrows with an `arrow` class and a `next` or `previous` class. CoralScrollCore automatically recognises the arrows and makes them clickable. When the first slide is active the left arrow button will be set to `:disabled` and a `js-disabled` class will be added.

``` html
<div class="coral-scroll__arrows">
    <button type="button" class="button arrow previous js-disabled" aria-label="previous slide button" name="previous slide button">
      {%- render 'arrow-left' -%}
    </button>
    <!-- end .previous -->

    <button type="button" class="button arrow next" aria-label="next slide button" name="next slide button">
      {%- render 'arrow-right' -%}
    </button>
    <!-- end .next -->

  </div>
  <!-- end .coral-scroll__arrows -->
```