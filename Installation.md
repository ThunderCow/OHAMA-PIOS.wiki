## Installation guidelines<br>

As this project is based on Raspberry PI with the Raspbian operative system, we will cover how one start the project or contribute towards it.

Below are some python libraries that you need to install or upgrade before working on this project. So, follow the instructions and run the commands given below.

## Installing / Upgrading python:

Since Raspbian already comes with Python (having older version), we have upgraded the version to use additional libraries as needed.

For showing the presentation of the data, you will need to have a browser capable for it, use your own flavor. 

### Installing plotly:

We install plot.ly for having the possibility to run a local server that can show us a web interface and present that sensor data.
Run these commands in command prompt or terminal to install plotly libraries:

"pip install dash-core-components==0.44.0"

"pip install dash-table==3.6.0"

"pip install dash-daq==0.1.0"

## Installing dash:

We have installed dash by plotly for having a web dashboard to present the data as graphics. This can show us the values as numbers with interactive graphics.

Run the given commands to install dash: "pip install dash==0.39.0"
"pip install dash-daq==0.1.0"