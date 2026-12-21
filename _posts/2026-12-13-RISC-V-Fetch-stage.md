---
title: "Building and Testing a RISC-V Fetch stage"
categories:
  - FPGA & Digital Design
  - Computer Architecture
tags:
  - TCL
  - Basys 3
  - Verilog
  - Vivado
  - Hades-V
header:
   teaser: /assets/riscv_fetch.png
---

## Introduction
So this is terribly late, but it's happening and for now that's what matters.
I'm working on completing the Hades-V challenge from earlier this year. This time 
I was completing the Fetch stage. Building the module itself wasnt much of a challenge 
at least that's what I think at the moment. We will know better later when we test the 
module in integration tests. Hint I think my incrementing of the PC[^1] is wrong.
Anyways, let's get around to how  building and verifying this thing went.

## How the Building went 
[Walkthrough Video](https://www.youtube.com/watch?v=fre75ZLJJLM)
So we are building a Fetch stage for  RISC-V CPU, this unit is responsible for fetching 
instructions from memory. Making sure we actually got an address at that stage and 
passing that instruction word[^2] on.

- We need to make sure that whenever we fetch an instruction we encounter no errors. 
- We need  to make sure that whenever we get an instruction we hold it, until the
next stage is ready
- If the next stage indicates a jump we should abandon the current fetch indicate a bubble 
and proceed with the jump address as the Program counter. 

The way I achieved this, was building a state machine that handled the described stages above 
see the snippets below. 

```sv 
always_comb begin
    if (rst) next_state = RESET;
    else if (status_backwards_in == pipeline_status::JUMP) begin
      next_state = JUMP;
    end else begin
      case (state)
        RESET: next_state = !rst ? FETCHING : state;
        FETCHING: next_state = wb.ack ? VALID : wb.err ? FAULT : state;
        FAULT: next_state = state;
        VALID: next_state = (status_backwards_in == pipeline_status::STALL) ? VALID : FETCHING;
        JUMP: next_state = FETCHING;
        default: next_state = RESET;
      endcase
    end
end
```

There's more to handle the actual states themselves, most of this was straight forward.
However I did have to watch of for some states in particular handling the stall, that
had to be watched from the sequential and combinational states. 

## Attempts at Verification 
Initially I wanted to test and verify my logic using COCOTB. This proved to be rather 
difficult. As this code use features I had not yet learnt how to verify interfaces 
and packages.

- Packages aren't so hard but in COCOTB I havent how to use their actual values, 
come to think I haven't learnt how to use Enums and their values in COCOTB. 
- The interfaces are anothe matter all together, Verilator does not support having
your top module having interface ports. In the end the solution to this is rather 
simple, all we have to do is make a wrapper module. 

I could get COCOTB going, however my code uses lots of packages that have structs
and ENUMS. Whose actual values I would  like to use in my verification rather than
numbers indicating the indexes of the values.
You can see my attempts here. 
[Attempt 1](https://www.youtube.com/live/kxBO0Zrog60)

## Succumbing to System Verilog
[Walkthrough Video](https://www.youtube.com/live/6uw9HU0Pguo)
Due to this I had to abandon COCOTB and use system verilog to write my actual tests. 

My wrapper module looks as follows. 

```sv
module sim_fetch_stage
(
    input logic clk,
    input logic rst,

    // Fetch outputs
    output logic [31:0] instruction_reg_out,
    output logic [31:0] program_counter_reg_out,

    // Pipeline control
    output pipeline_status::forwards_t status_forwards_out,
    input pipeline_status::backwards_t status_backwards_in,
    input logic [31:0] jump_address_backwards_in
);



    // Internal Wishbone interface
    wishbone_interface wb();

    // DUT
    fetch_stage dut (
        .clk(clk),
        .rst(rst),

        .wb(wb),

        .instruction_reg_out(instruction_reg_out),
        .program_counter_reg_out(program_counter_reg_out),

        .status_forwards_out(status_forwards_out),
        .status_backwards_in(status_backwards_in),
        .jump_address_backwards_in(jump_address_backwards_in)
    );

endmodule
```

As you can see in the walkthrough above this ended up being the best way for now.

## Possible Mistakes
I think the way am handling the PC incrementing is questionable, I think incrementing 
this value by 1 only handles the byte address whereas I should be using the word address.
This will be relatively easy to find out once I can run integration tests since. I have
didn't work on the wishbone slaves in this system. However at that point ths will be 
a two spot change in the tests and source.

## Where Next??
Next I worked on the Instruction decoder, which is part of the Decode stage of this pipeline. 
the video is up on the channel, however I will wait until I am done with the stage to 
actually do a write up. Maybe another week?


[^1]. Program Counter, holds the address of the current instruction that is being worked on
[^2]. Instruction word, depending on the bit native width of the CPU this is a number of bits
in our case it's a 32bit word. 
