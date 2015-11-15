# Gklee Tutorial
## Sesa and Flows

Welcome to the Gklee tutorial, where we will focus on the features specific
to Sesa, which includes a static analaysis pre-execution step which
informs the Gklee execution step in its management of flows.

For technical details, please see our information page at:

[http://formalverification.cs.utah.edu/GKLEE](http://formalverification.cs.utah.edu/GKLEE/) -- especially 'Practical Symbolic Checking of GPU Programs'

You are welcome to install Gklee on your machine, and it is very easy to do.
However, it does take some time, as there is a lot of infrastructure that
Gklee depends on.  Luckily, we have something already set up for you.
The AptLab system is a flexible virtual environment that you can access
from the world-wide-web without having an account (though you are limited
to a web-page console without an account).

So these are the steps that we will cover in this tutorial:

* Loading the AptLab website
** Selecting the Gklee project (system image)
* Analyzing the _read_write_race_0_ example program
** Review the source code
** Perform the static analysis phase (Sesa)
** Run Sesa annotated (byte) code through Gklee
** Read Gklee output
** Examine the generated flow graph

### Load AptLab Project
This section will assist you in loading Gklee in the virtual environment
_AptLab_.  No account is required, but having one will give you more
flexibility in running Gklee, such as having the ability to use your own
ssh session from your favorite console.

The first step is to access the website:
[https://www.aptlab.net/](https://www.aptlab.net/)

Once you are here, the site will ask you to supply your login credentials.
If you don't have these, just click the button _continue as guest_.

Now you will be on the _Start Experiment_ page:

![A view of AptLab](http://formalverification.cs.utah.edu/GKLEE/images/aptlab.png)

At this point, click on the _Change Profile_ button in order to select the
Gklee system image.  You will be presented with a list of profiles, and
a search box.  If you enter _gklee_ in the box, you'll find an Ubuntu image
for gklee.  Click _Select Profile_ to continue, and click through _next_ to
the _Finalize_ section, where you complete with _Finish_.

After some time at the experiment preparation area, your experiment will be
ready to run!  The page will look like this:

![Gklee Experiment Ready! in AptLab](http://formalverification.cs.utah.edu/GKLEE/images/aptlabExperimentReady.png)

You now have a console to do your Gklee experiments in.


### The example program, _read_write_race_0_

You may access this example program from the Github page if you like,
[https://github.com/Geof23/GkleeTests/blob/master/read_write_race_0/read_write_race_0.cu](https://github.com/Geof23/GkleeTests/blob/master/read_write_race_0/read_write_race_0.cu)
or
you can run Emacs inside of the AptLab website console:
![Gklee Experiment Ready! in AptLab](http://formalverification.cs.utah.edu/GKLEE/images/aptlabConsole.png)

* cd GkleeTests/read_write_race_0
* emacs -nw read_write_race_0.cu

Now that you have the example either loaded in Emacs or your browser window,
We may discuss features of this program.

As you may know, CUDA programs consist of code sections that run on
either host or GPU (or both!).  This is a fairly simple program that has
a single function, or GPU kernel, _device_global_.

We will disregard the host code located in _main_, which consists of mostly
memory operations (i.e. transfers to and from device memory).

This CUDA kernel performs three operations, in addition to two conditional
expressions, producing three branches of execution.  The operations are:
* compute a global thread index
* write index to global array
* read from global array, using an offset of our index
  and then write to the global array, at our index



### Perform the Analysis
### Examining the results
### Conclusion