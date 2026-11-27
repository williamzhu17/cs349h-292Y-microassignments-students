### Part A: Image Processing with Cellular Non-linear Networks [1 pt each, Q6 is 2 pts]

The `cnn.py` builds a cellular non-linear network for image processing problems, where an NxM cell cellular non-linear network
proesses an NxM image. The greyscale image is set with the `U` matrix, where 

You will be editing the `run_cnn()` function, which sets up the cellular non-linear network to process a random image from the 
MNIST dataset. The image is saved to `cnn_input.png`, and an animation of the CNN cell evolution over time is saved to `cnn.gif`.

Q1. Try the CNN with the A1, B1, and z1 parameters on the input image. What does the CNN do with the current parameter configuration? Does the result appear instantaneously?

 THE CNN does some type edge detection on the input image. The results do not appear instantaneously since it relies on time to settle down. 

----

Q2. Currently the cells initial values are all set to zero. How does the behavior change if they are randomly instantiated to a value between 0-0.1?

If they are randomly instantiated to a value between 0 and 0.1, this will result in taking a longer time to reach the saturated final result. By shifting up the value up from 0, which is between +1 and -1, this will result in taking more time to settle down to values. 

----

Q3. Next, enable `EXERCISE=2` this introduces 20% relative mismatch into the parameters. What happens when all three are perturbed -- do you still get the same result? Which of these parameters has the most significant impact when perturbed?

When all three a perturbed, the result looks different. Instead of the edges only being white, we have other parts of the image being white as well. The parameter with the most significant impact when perturbed is B. I ran three trials with only one of the parameters perturbed. On the trial that I ran with B perturbed, it was different from the original run. All of the others were about the same. 

---

Q4. Now, enable `EXERCISE=3` which uses a different set of parameters A2, B2, and z2. What does this parameterization of the CNN do?

For EXERCISE=3, it still does edge detection. The ending gif ends up similar to exercise 1. However, in this case CNN, we are using adjacent cell inputs rather than only the cell input itself. 

---

Q5. Now enable `EXERCISE=4` which introduces 20% relative mismatch to the parameters. What happens when all three are perturbed? How does this compare to when the template parameters A1, B1, z1 were mismatched.

When the three are perturbed, it seems that the output is still the same as the output in exercise 3. This is different to when the template parameters A1, B1, z1 were mismatched, as when those were perturbed, there was an output mismatch. 

---

Q6. Currently the CNN uses the clip function for saturation. What happens if your nonlinearity is imperfect, and actually implements a sigmoid? What happens? Do this by changing the `clip` function invocations to sigmoid function invocations and then rerunning some experiments. Make sure the sigmoid is properly centered so it performs the same operation as the clip function, but with smoother edges. 

When the nonlinearity is imperfect, I find that it takes a lot longer for the result to settle down. As a result, at the end of our simulations, we see more non black/white pixels and more inbetween pixels. 

---
Q7. Multiply the right-hand side of the differential equation by 10. This can be done by modifying the diffeqs function. What happens to the system? 

By multiplying the right-hand side of the diffeq, the output converges much faster. It starts find its way to its equilibrium significantly faster than prior runs. 

### Part B: Phase-Domain Oscillator-Based Computing [1pt/question]

We will next play with oscillator-based computing. I have written the code necessary to simulate the oscillator-based computing paradigm. The simulator will generate the time-series plots of the phase over time, the frequency over time, and an animation of the oscillators in the `images-obc` directory.

We will first experiment with oscillators that have the same natural frequency, but start off with random phases. The experimental setup is in the `simple_osc_phaseonly` function. The natural frequency of the oscillators is 1 khz or 1000 hz, and the phase is randomly instantiated to be between 0 and 2\pi. You can change the exercise you're doing by setting the `EXERCISE` variable.

Q1. Run the function unmodified -- this will simulate a set of free-running oscillators. How do the phase and the frequency change over time? Do the oscillators synchronize? Does the phase ever stop changing? How do frequency and phase relate?

The frequence remains the exact same over time. The phase, on the other hand, goes up, falls back down, and continues to go back up. This is because the phase keeps going up and the way it is plotted is a mod of 2pi. The oscillators do not synchronize. 

The phase does not stop changing. Frequency is the derivative of the phase change. Since frequency is constant, the phase changes in a constant manner. 

---

Q1b. How do frequency and phase relate? How does frequency relate to the slope of the phase trajectories?

The frequency is the derivative of the phase change. As a result, since frequency is constant, the phase slope is a constant upward without any changes in slope. 

-----

Q2. Enable `EXERCISE=2`, which couples all the oscillators together. What happens to the frequency as the system evolves? What happens to the phase as the system evolves? How can you tell when the frequency is synchronized (look at `freq.png`), how can you tell when phase is synchronized (look at `phase.png`).

The frequency of the oscillators together starts to converge to a value as the system evolves. However, although it converges closer to this value, each oscillators frequency oscillates around this frequency value at the same frequency. 

The phase of the oscillators together start to match as well. As time goes on, the phase of all of the oscillators match each one exactly. 

I can tell when the frequency is synchronized when the freq.png shoes each oscillator's frequency at the same value. I can also tell that the phase is synchronized when the lines in the phase.png all line up correctly. 

----

Q3. Enable `EXERCISE=3`, which couples all the oscillators together, but makes the coupling strength between oscillators 1/2 very weak. How does the phase evolution of this system compare to the phase evolution from the previous configuration? Do the oscillators all synchronize by the end of the simulation? 

The phase evolution of this system is similar to the previous configuration. However, we see a bit more noise. For example, at around 8-10 t, osc0 and osc2 starts to break away from osc1 and osc3 briefly. Further it also takes more time for the phase to converge. However, eventually, at the end of the simulation, the phases do converge. Regarding frequency, we also see more noise, but at the end the frequency does seem to eventually converge. 

----

Q4. Enable `EXERCISE=4`, which couples oscillators 0-1, and 2-3 together and negatively couples oscillators 1-2 together. How does the phase evolve over time in this problem setting? Which oscillators synchronize? Which oscillators do not?

For this simulation, osc0 and osc1 phases converge while osc2 and osc3 phases converge. However, each of their phases are like inverses of one another. As a result, osc0/1 and osc2/3 do not converge with one another with phase. They have the same pattern, but they are always off. However, for frequency, they do seem to still converge. 

### Part C: Frequency-Domain Oscillator-Based Computing with Non-idealities [1pt/question]

Next, we implement a modified version of the frequency-domain oscillator-based computing network from the "A Nanotechnology-Ready Computing Scheme based on a Weakly Coupled Oscillator Network" paper. This network has two "core" oscillators that operate at 5.6 and 5.8 Hz and one "input" oscillator A that can be set to anywhere between 5-6.8 Hz. The coupling strength between core oscillators is 0.4 and the coupling strength between the core and input oscillator is 1.2. The core oscillators will tend to synchronize when the input oscillator is in a certain frequency range. 

Q1. Enable `EXERCISE=1` -- this disconnects the input oscillator "A" from the network. What happens to the frequency of the core oscillators when this happens?

When we disconnect the input oscillator from the network, the two core ones eventually converge in frequency. 

---

Q2. In Exercise 1, do the oscillators that synchronize in frequency also take on the same phase?

Yes. The two core oscillators that synchronize in frequency also end up taking on the same phase. 

---

Q3. Enable `EXERCISE=2` -- this sets the frequency of oscillator "A" to a medium frequency (5.8) and reconnects input oscillator "A" to the system. What happens to the oscillator network? Which oscillators synchronize in frequency? Which oscillators synchronize in phase? 

When oscillator A is reconnected to the system, all thre oscillators end up synchronizing in frequency. Further, all three oscillators also synchronize in phase. 

----

Q4. Enable `EXERCISE=3` -- this sets the frequency of oscillator "A" to a low frequency (1.0) and reconnects oscillator "A". What happens to the oscillator network? Which oscillators synchronize in frequency? Which oscillators synchronize in phase?

In this setup, the two core oscillators end up synchronizing in frequency and phase. However, the input oscillator A does not end up synchronizing with them and has a different phase and frequency. 

----

Q5. Enable `EXERCISE=4` -- this sets the frequency of oscillator "A" to a high frequency (11.0). Again what happens?

Again, like in the previous setup, the two core oscillators synchronize in frequency and phase while the input oscillator "A" does not synchronize. 

----

Q6. Enable `EXERCISE=5` - -this sets the frequency of oscillator "A" to a low frequency that is closer to 5.6-5.8. What is the synchronization behavior you observe?

In this case, I see that the frequency of all three oscillators do converge. However, the phase is still slightly off. The two core oscillators converge with one another on phase, but the input oscillator A still has a slight offset from them. 

### Part D: Grade Optimization with Integer Linear Programming [6 pts]

Next we will use integer linear programming to optimize your grace days to maximize your grade. Look at `grade_optimizer.py`, which has the scaffold and an example grade report. The scaffold code has comments indicating where you should add constraints and modify expressions.

Q1. What are the variables in this constraint problem? Are they integer or real variables? [1 pt]

The variables in this constraint problem is the number of grace days allotted to each assignment. These are integer variables. 

---

Q2. Fill in the constraints / update the necessary expressions and run the solver. Don't worry about handling the fact that we can't apply grace days to the final proposal deadline. What's the optimal assignment of grace days for the example grade report? What grade is achieved? [5 pts]

The optimal assignment of grace days for the example grade report was to give 2 grace days to the survey and 1 grace day to the final. With this assignment, the optimal grade was around 0.893. 
