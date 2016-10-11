
### Empty Methods to re-define

Here is a simple example, doing nothing to extend in your code. 

``` ruby
class SobyPlayer

def custom_setup
     ## Your code Here, is called once.
     @setup_done = true
end

def custom_pre_draw
     background 255
     return unless @setup_done
     ## Your code Here is called before drawing the presentation.
end

def custom_post_draw
    ## your code here is the last drawing code (after the background and the presentation)
end 

def slide_change 
   ## This function is called when we go from one slide to another. 
end

end
```


### Use the internal variables of the player

The player has a few member variables and functions that you can use.  

``` ruby
## you can a load a presentation 
set_prez next_presentation

## next slide. 
next_slide
## previous slide.
prev_slide

## go to a specific slide
goto_slide 1  # going to slide 1

# get the number of the slide
puts @current_slide_no.to_s

```

### Load a presentation 

``` ruby 
    path = presentation_path + "/presentation2.svg"
    @presentation2 = Soby::load_presentation path
```

### Methods to redefine 

Methods such as the slide_number can be tweaked for a more personal style. 

``` ruby 
# default version 
 def display_slide_number
    # Slide number
    push_matrix
    translate(@width - 40, @height - 45)
    fill(30)
    strokeWeight(3)
    stroke(190)
    ellipseMode(CENTER)
    ellipse(18, 22, 35, 35)
    fill(255)
    noStroke
    textSize(20)
    text(@current_slide_no.to_s, 10, 30)
    pop_matrix
  end

  ## alias a function, so it can be redefined without being erased
  alias :default_display_slide_number :display_slide_number
```