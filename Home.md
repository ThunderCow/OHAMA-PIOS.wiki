<h1>Welcome to the OHAMA-PIOS wiki!</h1>

**Introduction:**

The project will cover different fields within Open Source. We have a plan to handle some challenges that have relations with everyday events and people need to know like temperature, humidity, sound pollution, and air quality. Because of these challenges, we are going to measure such events regarding the atmosphere around us by special sensors using Open Source codes.


<h2>Startup guide:</h2>

To start working orderly in the project, we need to 
1. set up Raspberry Pi (that means assemble Raspberry Pi parts which are needed to work with).<br>
2. Follow the installation section (the software you need to install and upgrade in order to work on the project ).<br> 
3. Clone the code from GitHub.<br>
4. Make some changes if you wish to and run it.

<details>
    <summary>Hidden text</summary>
We have already done the previous procedures after that we connected a temperature sensor to the raspberry pi and wrote some codes relating to that after importing senseHat and datetime, for example <b> sense_data.append("%.2f" % sense.get_temperature()) </b> . Thus, we checked out temperature, humidity, and pressure.
</details>


<h2>Installation guidelines</h2>
<details><Summary>Below are some python libraries that you need to install or upgrade before working on this project. So, follow the instructions and run the commands given below.<br></Summary>

<br>**Installing plotly:**

We install plot.ly for having the possibility to run a local server that can show us a web interface and present that sensor data.<br>
Run these commands in command prompt or terminal to install plotly libraries:

"pip install dash-core-components==0.44.0"

"pip install dash-table==3.6.0"

"pip install dash-daq==0.1.0"

**Installing dash:** 

We have installed dash by plotly for having a web dashboard to present the data as graphics. This can show us the values as numbers with interactive graphics.

Run the given commands to install dash:
"pip install dash==0.39.0"  
"pip install dash-daq==0.1.0" 

**Upgrading python:**

Since Raspbian already comes with Python (having older version), we have upgraded the version to use additional libraries as needed.    
</details>

<h2>Want to enhance the project:</h2>
