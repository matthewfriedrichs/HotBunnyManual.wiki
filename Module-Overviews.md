Hello and thank you for purchasing Hot Bunny! Hot Bunny is a collection of three modules for VCV Rack. This manual will walk you through how to use each module by example, so you will need to download the example patches to get the most from this manual.

**Before proceeding, please download the example patches!**
https://github.com/matthewfriedrichs/HotBunnyManual

Now let's start with: **Example 01 What is Hot Bunny?**

Hot Bunny is a very CPU efficient module that produces four uncorrelated random functions. As you can see in the patch, there are four scope modules that show the output of the functions. All outputs are surrounded by black boxes, and the orange LEDs above the outputs also show the current voltage that they are outputting.

Now let's learn how to read the front panel markings. The front panel is laid out in such a way that it is a self-documenting flow chart. A patch point surrounded by black is an output. A patch point surround by gray is an input. A knob surround by gray affects the input it is connected to. A knob that is connected to an output via a black line directly affect that output. A knob that is connected to an input via a gray line is directly affected by that input. This means that the top knob attenuates the input, and that result is then added to the knob beneath it.

* **HINT**
  * The above holds true for every single module in this set. Once you learn how the flow works, you can apply it to all of the modules!

With that out of the way, we can now move the knobs on the module! The big knob on Hot Bunny simply changes the rate of the random functions. This rate can be changed by the input. Turn up the attenuator on the input, and you will now see that all four random functions will speed up and slow down with the LFO.

The rate knob sets an internal voltage from 0V to 10V, and that decides the random rate. We will now set the LFO to sweep the full range of the random rates. First, set the UNI/BI switch on the LFO to UNI. This sets the LFO to sweep from 0V to 10V. Now set the rate knob on Hot Bunny to 0V. Finally, set the input attenuator all the way to 1V. The LFO is now changing the rate without any outside influence. In most cases, this is not particularly useful.

So let's make it useful! The attenuator basically selects a range you want to modulate the parameter by Set it to about 9 O'clock and then right click the rate knob to set it back to its default value. You should now see that all four random functions now have subtle fluctuations every now and then. A very useful trick is to use a square wave to modulate the rate like this.

* **Before moving on...**
  * Hot Bunny is random by nature. It is not meant to be synchronized or tamed by clocks. It is as random as it can get! However, the next module, March Hare, is built to be synchronized to an external clock!

Let's move on to: **Example 01 What is March Hare?**