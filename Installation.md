## Installation guidelines<br>

<p align=”justify”> As this project is based on Raspberry PI with the Raspbian operative system, we will cover how one start the project or contribute towards it.

Below are some python libraries that you need to install or upgrade before working on this project. So, follow the instructions and run the commands given below.</p>

## Installing / Upgrading python:
<p align=”justify”> 
Since Raspbian already comes with Python (having older version 2.x), we have upgraded the version to use additional libraries as needed that is uses the version 3.x.
</P>
### Installing plotly:
<p align=”justify”> 
We install plot.ly for having the possibility to run a local server that can show us a web interface and present that sensor data.
Run these commands in command prompt or terminal to install plotly libraries:
</P>

```console
ohama@tech:~$ pip install dash-core-components==0.44.0
ohama
```

```console
ohama@tech:~$ pip install dash-table==3.6.0
ohama
```

```console
ohama@tech:~$ pip install dash-daq==0.1.0
ohama
```

## Installing dash:
<p align=”justify”> 
We have installed dash by plotly for having a web dashboard to present the data as graphics. This can show us the values as numbers with interactive graphics.
</p>

Run the given commands to install dash: 

```console
ohama@tech:~$ pip install dash==0.39.0
ohama
```