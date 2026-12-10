---
title: "No GUI TCL ILA with Vivado for CI & Remote"
categories:
  - Computer Architecture
  - FPGA & Digital Design
tags:
  - TCL
  - Nexys A7
  - Verilog
  - Xilinx
header:
   teaser: /assets/tcl_ila.png
---


# No GUI TCL ILA with Vivado for CI & Remote 
[Walkthrough Video](https://www.youtube.com/live/cMFnV2fMkRI)


I have a long term video pipeline project where I am trying to build a high speed camera with object 
tracking. At the moment I am working on the adding a DVP image source. The issue is that the camera's 
control interface is quite flaky and often hangs when I try to start the video.

I need to check where the issue is, whether it's in my logic. My connections to the camera or at the 
pin interface. Often when stuff like this happens its really cumbersome to connect an Logic analyzer,
rearrange the wires and still get something with a clean connection. Luckily the Nexys A7 I am using 
comes with an Integrated Logic Analyzer that we can use to approach this issue. 

Now this can all be done using the [GUI using this guide](https://docs.amd.com/r/2025.2-English/ug936-vivado-tutorial-programming-debugging/Using-the-Vivado-Integrated-Logic-Analyzer)


## Find the net Names after synthesis
When synthesis runs, it can end up renaming internal nets, and the ones we want to analyse happen to 
be internal.

So the first thing to do is enable  a checkpoint after syntheis in `build.tcl`. 

```diff 
-#write_checkpoint -force $outputDir/post_synth.dcp
+write_checkpoint -force $outputDir/post_synth.dcp
```
After this run the build as normal and check the net names, in our case we want the following ones.
    - con_scl_t 
    - con_scl_i 
    - con_sda_t 
    - con_sda_i
    - camera_clk 
    - bus_active

When the build is done, lets run vivado in tcl mode, find and note all the net names we need. 

``` tcl 
vivado -mode tcl
open_checkpoint obj/post_synth.dcp
get_nets con_scl*
get_nets con_sda*
get_nets -hier *bus_active*
get_nets clk_camera
close_design
exit
```

Each get_nets command will return a netname note this down as we will use it in the next step.


## Add ILA to the build and Hook up probes 
Now that we have the names of the nets we need let's instatiate an ILA core and connect some 
probes to the nets that we have indentified the change to `build.tcl` look as follows. 

```tcl 
+# ------- ILA for I2C -------------
+create_debug_core u_ila_0 ila
+set_property C_DATA_DEPTH 65536 [get_debug_cores u_ila_0]
+
+# clock
+set_property port_width 1 [get_debug_ports u_ila_0/clk]
+connect_debug_port u_ila_0/clk [get_nets clk_camera]
+
+# probe0 exists
+set_property  port_width 1 [get_debug_ports u_ila_0/probe0]
+connect_debug_port u_ila_0/probe0 [get_nets con_scl_i]
+
+# create, size, connect probes
+create_debug_port u_ila_0 probe
+set_property port_width 1 [get_debug_ports u_ila_0/probe1]
+connect_debug_port u_ila_0/probe1  [get_nets con_scl_t]
+
+create_debug_port u_ila_0 probe
+set_property port_width 1 [get_debug_ports u_ila_0/probe2]
+connect_debug_port u_ila_0/probe2  [get_nets con_sda_i]
+
+create_debug_port u_ila_0 probe
+set_property port_width 1 [get_debug_ports u_ila_0/probe3]
+connect_debug_port u_ila_0/probe3  [get_nets con_sda_t]
+
+create_debug_port u_ila_0 probe
+set_property port_width 1 [get_debug_ports u_ila_0/probe4]
+connect_debug_port u_ila_0/probe4  [get_nets crw/sccb_c/bus_active_reg_reg_0]
+# ----- End I2C ILA ---------------------------------
```

The  after the step that writes the bit stream we need to make a debugger bistream as well and
this uses the folllowing directive.

```tcl 
@@ -85,5 +116,6 @@ report_drc -file $outputDir/post_imp_drc.rpt
 #set_property SEVERITY {Warning} [get_drc_checks NSTD-1]
 #write_verilog -force $outputDir/cpu_impl_netlist.v -mode timesim -sdf_anno true
 write_bitstream -force $outputDir/final.bit
+write_debug_probes  -force $outputDir/final.ltx
```

Now we have the core instatiated and the probes all connected, the next step is to build the design 
as normal and flash it to the device.


## Program the bitstreams 
Now once we have both the ltx and bin build we need to flash them to the device and make it ready to 
provide the signals we need.
On my setup I have a button that I press to run the setup process that I want to probe. So I'll do
the following. 

```
open_hw_manager
connect_hw_server
open_hw_target
set dev [lindex [get_hw_devices xc7a100t*] 0]
current_hw_device $dev
set_property PROGRAM.FILE obj/final.bit $dev
set_property PROBES.FILE obj/final.ltx $dev
program_hw_devices $dev
refresh_hw_device $dev
set ila [lindex [get_hw_ilas -of_objects $dev] 0]
get_hw_probes -of_objects $ila     ;# should list the chosen probes
```
All this does is access the FPGA using JTAG, flash the bitstram and probes binary and we can confirm this by 
checking the probes we identified.

```tcl
 Vivado% get_hw_probes -of_objects $ila
con_scl_i con_scl_t con_sda_i con_sda_t crw/sccb_c/bus_active_reg_reg_0
```

## Monitor the signals, Capture the waves and save them
The FPGA is programmed, and the probes are setup. Only a few more steps remain till we have our waves. 
My situation today is that while I run setup control commands to the camera sometimes the system remains in 
a bus active state and thus never complete setting up. 

What I want to check is when the SCL line falls while the FPGA is releasing it, This should not happen in 
normal operation since the FPGA should always drive SCL. This trigger would only fire if something outside 
pulls the SCL down. 

Let's set up this trigger

```tcl
set_property CONTROL.DATA_DEPTH 65536 $ila
set_property CONTROL.TRIGGER_POSITION 60000 $ila
set_property CONTROL.TRIGGER_CONDITION AND $ila
set_property TRIGGER_COMPARE_VALUE eq1'b1 [get_hw_probes con_scl_t -of_objects $ila]
set_property TRIGGER_COMPARE_VALUE eq1'bF [get_hw_probes con_scl_i -of_objects $ila]
run_hw_ila $ila
# >>> now press btn[2] ONCE on the board <<<
wait_on_hw_ila -timeout 1 $ila
```
The timeout here is in minutes and the command returns when the trigger fires. 

- Here we set the number of samples by setting the `DATA_DEPTH`. 
- Then we set the trigger position in the `TRIGGER_POSITION`, this keeps around 
300ns before the trigger.
- The `TRIGGER_CONDITION` makes it so that all the involved probes are true.
- The two `TRIGGER_COMPARE_VALUE` rell the ILA what the probes must look like to trigger 
to fire, eq'b1 says to watch for the con_scl_t to be 1 and eq'bF says to watch for the 
con_scl_i to have a falling edge.
- The we run the ILA and wait on it to return


```tcl
INFO: [Labtools 27-1964] The ILA core 'hw_ila_1' trigger was armed at 2026-Dec-10 12:27:41
Vivado% wait_on_hw_ila -timeout 1 $ila
Vivado% set_data [upload hw_ila_data $ila]
INFO: [Labtools 27-1966] The ILA core 'hw_ila_1' triggered at 2026-Dec-10 12:27:46
Vivado% set data [upload_hw_ila_data $ila]
Vivado% write_hw_ila_data -vcd_file capture_start.vcd $data
/home/zacck/Documents/eng/hdl/vivado/cam_to_dvi/capture_start.vcd
```

Once it returnd we upload the waves to a vcd file and from there on we can use and observe the VCD like
a normal vcd file with GTKWave or some such like program. 


Happy Debugging! Let's go!




