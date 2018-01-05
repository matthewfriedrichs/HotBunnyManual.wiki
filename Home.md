Hello and thank you for purchasing Hot Bunny! Hot Bunny is a collection of three modules for VCV Rack. This manual will walk you through how to use each module by example, so you will need to download the example patches to get the most from this manual.

**Before proceeding, please download the example patches!**
https://github.com/matthewfriedrichs/HotBunnyManual

Now let's start with: **Example 01 What is Hot Bunny?**

Hot Bunny is a very CPU efficient module that produces four uncorrelated random functions. As you can see in the patch, there are four scope modules that show the output of the functions. All outputs are surrounded by black boxes, and the orange LEDs above the outputs also show the current voltage that they are outputting.

Now let's learn how to read the front panel markings. The front panel is laid out in such a way that it is a self-documenting flow chart. A patch point surrounded by black is an output. A patch point surround by gray is an input. A knob surround by gray affects the input it is connected to. A knob that is connected to an output via a black line directly affect that output. A knob that is connected to an input via a gray line is directly affected by that input. This means that the top knob attenuates the input, and that result is then added to the knob beneath it.

* **HINT**
  * The above holds true for every single module in this set. Once you learn how the flow works, you can apply it to all of the modules!



Now let's talk about the top two knobs and the one CV input. All patch points surrounded by light gray are inputs, and therefore the knob also surrounded by light gray affects that input. Let's put that to the test! Raise the value of the input attenuator surround by gray, and you will now see that the rate of random output now fluctuates with the LFO. If you unplug the LFO, the rate will stop fluctuating. When nothing is plugged into the intput, the top knob does nothing as 0 * x is always 0.

