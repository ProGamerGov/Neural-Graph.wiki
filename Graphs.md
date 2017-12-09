---

# Optimizer ADAM VS L-BFGS and Other Miscellaneous Neural-Style Settings:

![](https://i.imgur.com/absiOwx.png)

Direct link to the graph: https://i.imgur.com/absiOwx.png

The corresponding Neural-Style outputs at 1500 iterations: https://i.imgur.com/ZipdB6I.jpg

All the graphs are made with these Neural-Style parameters unless specified: 

`th neural_style_csv.lua -num_iterations 1500 -image_size 640 -print_iter 1 -content_image IMG0022.png -style_image landscape_pallette_knife__by_yegonizer-d8nvfls.jpg -backend cudnn -cudnn_autotune 2>&1 | tee ~/neural-style/control_log.log`

Content Image: https://i.imgur.com/oVfNrjP.jpg

Style Image: https://i.imgur.com/5KTFpQj.jpg

The "245 style images" graph is made with the same content image, but instead of the same style image, it is [made with](https://gist.github.com/ProGamerGov/c1f076d5f3921e390ba500d3fddaaf89) Deviantart user [micko-vic](http://micko-vic.deviantart.com/)'s entire gallery of artwork.


---

# Style Scale:

![](https://i.imgur.com/su2ohX7.png)

Direct link to graph: https://i.imgur.com/su2ohX7.png

The corresponding Neural-Style outputs at 1500 iterations: https://i.imgur.com/KexzgTh.png

`th neural_style_csv.lua -num_iterations 1500 -image_size 640 -print_iter 1 -content_image IMG0022.png -style_image landscape_pallette_knife__by_yegonizer-d8nvfls.jpg -style_scale 1 -backend cudnn -cudnn_autotune 2>&1 | tee ~/neural-style/control_log.log`


---

# jcjohnson's starry_stanford.sh:

![](https://i.imgur.com/MmtXeIc.png)

Direct link to graph: https://i.imgur.com/MmtXeIc.png

The corresponding Neural-Style outputs: https://i.imgur.com/tZbdldF.jpg, https://i.imgur.com/RL180uh.jpg

This graph showcases the differences between the size of your style image, using [jcjohnson's starry_stanford.sh](https://github.com/jcjohnson/neural-style/blob/master/examples/multigpu_scripts/starry_stanford.sh).


---

# What do the spikes on the graph mean?


![](https://i.imgur.com/PPuunSp.png)

Direct link to graph: https://i.imgur.com/PPuunSp.png


Iteration 1420-1450: https://i.imgur.com/TidQDrZ.gifv

Iteration 1390-1420: https://i.imgur.com/bzf1D9g.gifv


Up Close View of a graph composed of a single giant spike:


![](https://i.imgur.com/sVWAZEY.png)

Direct link to the graph: https://i.imgur.com/sVWAZEY.png

Iterations 00-20: https://i.imgur.com/7HL9XDg.jpg

Iterations 00-20 in gif form: https://i.imgur.com/RYGq6KM.gifv

---

# Different `-normalize_gradients` Values:

![](https://i.imgur.com/ChNp74i.png)

Direct link to graphs: https://i.imgur.com/ChNp74i.png

The corresponding Neural-Style outputs at 1500 iterations: https://i.imgur.com/3gKyPpM.png

Using: https://github.com/jcjohnson/neural-style/pull/374

---

# Observations: 

* `-normalize_gradients` seems causes the content loss value to increase over time. 

* When one achieves an aesthetically pleasing out while using `-normalize_gradients`, the other parameters are fine tuned to invert the upward content loss trend typically caused by the `-normalize_gradients` parameter.  

* `-optimizer adam` and `-optimizer lbfgs` create distinct loss graph patterns. 

* Changing the `-style_weight` and `-content_weight` all affect the graph as you would expect.

* Each subsequent multires step has a steeper slope than the previous step.

* The more "smooth" the total loss line on the graph, the better the output?

* Neural-Style can correct the loss function after spikes in the graph, but iterations in the spike will look worse if they are saved. So leaving the option open to use an iteration that's a few iterations before or after you target iteration count, will make sure you get the best possible output.

---