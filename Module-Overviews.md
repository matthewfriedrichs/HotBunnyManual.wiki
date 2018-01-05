Hello and thank you for purchasing Hot Bunny! Hot Bunny is a collection of three modules for VCV Rack. This manual will walk you through how to use each module by example, so you will need to download the example patches to get the most from this manual.

**Before proceeding, please download the example patches!**
https://github.com/matthewfriedrichs/HotBunnyManual

Now let's start with: **Example 01 What is Hot Bunny?**

Hot Bunny is a very CPU efficient module that produces four uncorrelated random functions. As you can see in the patch, there are four scope modules that show the output of the functions. The four functions are as follows: sample and hold, smooth random, random gates, and random slopes. Each random function is equally weighted, and they all have a range of 0V to 10V.

Now let's learn how to read the front panel markings. The front panel is laid out in such a way that it is a self-documenting flow chart. A patch point surrounded by black is an output. A patch point surround by gray is an input. A knob surround by gray affects the input it is connected to. A knob that is connected to an output via a black line directly affects that output. A knob that is connected to an input via a gray line is directly affected by that input. This means that the top knob attenuates the input, and that result is then added to the knob beneath it.

* **HINT**
  * The above holds true for every single module in this set. Once you learn how the flow works, you can apply it to all of the modules!

With that out of the way, we can now move the knobs on the module! The big knob on Hot Bunny simply changes the rate of the random functions. This rate can be changed by the input. Turn up the attenuator on the input, and you will now see that all four random functions will speed up and slow down with the LFO.

The rate knob sets an internal voltage from 0V to 10V, and that decides the random rate. We will now set the LFO to sweep the full range of the random rates. First, set the UNI/BI switch on the LFO to UNI. This sets the LFO to sweep from 0V to 10V. Now set the rate knob on Hot Bunny to 0V. Finally, set the input attenuator all the way to 1V. The LFO is now changing the rate without any outside influence. In most cases, this is not particularly useful.

So let's make it useful! The attenuator basically selects a range you want to modulate the parameter by Set it to about 9 O'clock and then right click the rate knob to set it back to its default value. You should now see that all four random functions now have subtle fluctuations every now and then. A very useful trick is to use a square wave to modulate the rate like this.

* **Before moving on...**
  * Hot Bunny is random by nature. It is not meant to be synchronized or tamed by clocks. It is as random as it can get! However, the next module, March Hare, is built to be synchronized to an external clock!

Let's move on to: **Example 02 What is March Hare?**

March Hare is my personal favorite module of the bunch. It combines the random functions of Hot Bunny, a clock with four divisions, and a wavetable LFO into the deepest random module that is currently available for VCV Rack.

First and foremost, the clock on the left of the module is not normalized to either the synced random or the synced LFO. A clock will need to be connected to the clock inputs on both of them to get them synchronized to the beat. The clock has four outputs. The top output is the master clock rate, and each output below it divides that master rate by two. This means that the bottom output is 8 times slower than the top output.

Now let's discuss how the clock is used in this patch. The top clock output is connected to the synced random, and the clock output below that is connected to the synced LFO. This means that for every cycle of the LFO, there will be two randomly generated voltages from each of the randoms. The bottom clock output is connected to the clock input of the sequential switch. The sequential switch is switching between the four random outputs. For every 8 cycles of the synced random, the sequential switch will change the random function. As you can see, there is already quite a bit of rhythmic mixing in this very basic patch.

Now let's talk about the most exciting part of the module, the wavetable LFO. The LFO has 64 shapes that can be smoothly faded between, and they increase in complexity and randomness from left to right. Sweep the large shape knob for the synced LFO to see all of the different shapes.

* **HINT**
  * You can CTRL + click and drag to morph though the shapes in a more controlled manner.

Set the shape knob back to 0V. Now turn the shape input attenuator all the way up to 1V. The triangle LFO will now sweep through all of the possible shapes equally. Notice how the output now looks like a set of white noise; **this is not by accident.** The range of the shape modulation essentially controls how random the output is. Set the shape input attenuator to around 8 O'Clock. Now you will see a randomized set of the typical synthesizer waves. Let's synchronize these random changes!

Take the second from the top clock output and run it to the synced random clock in. Run the sharp output of the synced random to the shape CV input, and now you will get a new random waveshape every single cycle! Now start to slowly sweep the shape knob. Notice how each set of waves seem to match each other? This is very useful, as a set of "random" and similar waves can then be controlled in time using the synced random to generate a truly random set that will not repeat! Now would be a good time to switch your CV input from the sharp output to the smooth output. Now a completely random data set will be generated in time to the clock. You can even get another set by setting the clock in on the synced random to a lower output on the clock. This will guarantee that one half of the wave is made up of entirely different data.

* **So what exactly does all of that mean?**
  * With clever application of the wavesahpe knob and the range of modulation, many colors of noise and random modulation are possible with March Hare that simply are not possible with any other module.

Before we move on to Carrot Patch, I would like to tempt you with the knowledge that March Hare can run at audio rates by using an oscillator as the clock input. Simply run the output through a high pass filter or shift it down by 5V to get it acting as a normal oscillator.

* **Take the time to experiment!**
  * Take the patch idea above and make it a reality! It is covered in example 09, but why wait for a good thing?