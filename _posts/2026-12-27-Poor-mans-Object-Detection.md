---
title: "Poor man's Object Tracking using Color Spaces"
categories:
  - FPGA & Digital Design
tags:
  - TCL
  - Verilog
  - Vivado
  - Video pipelines
header:
   teaser: /assets/color_spaces.png
---

[Walkthrough Video](https://www.youtube.com/live/AdBqEE0jJCc)
## Introduction: Color Spaces and Object Tracking

In my long running video pipelines project[^1] I am currently working in the middle
of the pipeline. I have frames coming in from a camer and going out to a screen. 
A feature I would like to implement is to have simple object detection using say a color. 
In order to do this since my video framing is based on Racing the Beam[^2], as each 
pixel goes by I would like to decide if it falls withing a certain threshold of some. 
Color and later when I have the whole frame compute the center of the pixels that 
are in the threshold.

You may notice this, this is really just a simple Center of Mass[^3] calculation, 
yes the very same one from your physics class.
How we will do this is by ignoring brightness and using Cr and Cb from the YCrYCb color space. 

## Color Spaces vs Color Models
First of what are these?
- Color model refers to the mathematical representation of colors. It defines the 
way colors can be represented using numeric values. 
Think of terms such as RGB, CMYK and such like. 

- color space refers to the specific range of colors that can be displayed or printed 
within a given color model. In other words, color space defines the gamut of colors 
that can be produced by a specific device, such as a monitor.
Think of terms such as YCrCb, sRGB

We use the color model to describe the colors to the computers, and the color space 
to produce the range of the colors we can produce. Consider the gradient starting from 
Red going through Blue and ending in Green. Or the other way if you happen to be Little
Endian. 

Let's look at an example image in YCrCb, the image below shows the original image, 
and the Y, Cr and Cb 

Y - Represents the brightness 
Cr - Represents the Red chrominance component 
Cb - Represents the Blue chrominance components,

The chromincance component is the difference between the colot and the luma of 
course this is an over simplification, there is some nuance in doing this, what 
with considering all the coefficients and arithmetic done to arrive to this.

![RISC-V Logo in RGB and YCrCb](/assets/color_spaces.png)

We can compute these channels and not necessarily show them or show them if we wish.
Now with the computation and a threshold that is used to check if a pixel falls in a certain 
zone we can compute an are covered by these pixels. 

## How ours works
In the image above consider the orange part of the RISC-V logo in the image above, notice 
that in both Cr and Cb this area appears more prominent and if we set the correct thresholds 
for this color. We can mask all these pixels and render say a target, bounding box or some other 
sprite around this area. 

And voila! we have naive and simplistic object detection, Now for the tracking if we do this for 
ever frame that comes past we and do the rendering for each frame we have naive object detection 
and tracking!

We have a module that takes in each pixel and its metadata including, its position, whether it falls 
in our threshold. 

```
// tally masked pixels and find their center of mass
  logic [10:0] x_coo, x_coo_calc;
  logic [9:0] y_coo, y_coo_calc;
  logic new_com;

  center_of_object com_m (
      .clk(clk_pixel),
      .rst(sys_rst_pixel),
      .pixel_x(h_count), // input x
      .pixel_y(v_count), // input y
      .pixel_valid(mask), // threshold input
      .calculate((new_frame)), // when to calculate 
      .com_x(x_coo_calc), // center x output
      .com_y(y_coo_calc), // center y output
      .com_valid(new_com) // if item is inframe
  );

  // update center of mass  based on new_com signal
  always_ff @(posedge clk_pixel) begin
    if (sys_rst_pixel) begin
      x_coo <= 0;
      y_coo <= 0;
    end
    if (new_com) begin
      x_coo <= x_coo_calc;
      y_coo <= y_coo_calc;
    end
  end
```

Checkout the walkthrough video to see how this module actually works and how I tested it. 

## As usual How we Implemented and Tested it
This time I was actually successful in testing my module using COCOTB to test my module 
albeit I did trip myself up with a few items.

- Firstly the com_valid signal is supposed to be a single cycle signal, I had to adjust 
my state machine so that signal when asserted would not last more than one clock cycle. 
- We use a 32 bit integer divider to calculate these values, the x and the y calculations 
have different latencies. Hence I needed to be make intermediate signals to hold my states 
and information. 



[^1] Video pipelines project: [cam_to_dvi on Github](https::/github.com/zacck/cam_to_dvi) 
[^2] How Racing the beam works [projectf ](https://projectf.io/posts/racing-the-beam/)
