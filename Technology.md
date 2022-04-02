There is no preferred or favored language, libary, framework, application, tool,
or technology for this competition. Some are better suited to this task than
others (and not necessarily the ones you think!). Anything is allowed (provided
you are the author of your own work).

<br>

What's Available?
-----------------

### **Python**

A popular choice these days, and for good reason. You have both _Anaconda_ and
_Jupyter_ at your disposel. If you need additional packages we recommend you
create your own Anaconda environment. You'll need to first make the `conda`
command available by loading it using the _module_ system. Then you can create,
manage, and activate/deactive your environments in the expected way.

```
trainXX@halstead-a123:~ $ module load anaconda/2020.11-py38
trainXX@halstead-a123:~ $ conda create -n my_env python=3.8 ipython ipykernel ...
trainXX@halstead-a123:~ $ conda activate my_env
```

To make an environment available to Jupyter, you need to install its _kernel_ specification.

```
trainXX@halstead-a123:~ $ conda activate my_env
trainXX@halstead-a123:~ $ ipython kernel install --user --name my_env --display-name "Python (MyEnv)"
```

<br>

### **R**

Arguably the second big top choice in the data science community. You can access R in a similar
fashion as for Python described above. Load R and its additional components via the _module_
system.

```
trainXX@halstead-a123:~ $ module load r
trainXX@halstead-a123:~ $ Rscript ...
```

You can install packages in the usual way. Additionally, _RStudio_ is available from both the
remote desktop and via _RStudio Server_ from Gateway.

**Note: We strong recommend you use our ~/.Rprofile available from our user guide.**

https://www.rcac.purdue.edu/knowledge/halstead/run/examples/apps/r/rprofile


<br>

### **MATLAB&reg;**, &nbsp; **Mathematica&reg;**, &nbsp; **...**

There are numerous other languages and applications that are common in science and engineering,
if less so in "data science", that are available on the cluster. If you have questions about the
availability of a particular language or application just ask the competition organizers.


<br>

### **C** / **C++** / **Fortran** / **...**

Both GCC and Intel compilers are available on the cluster.


<br>

### **Something Missing?**

Just ask.

<br>

---

Previous: **[Resources](Resources)** &nbsp; | &nbsp;
Next: **[Presentation](Presentation)**
