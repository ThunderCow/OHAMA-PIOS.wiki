<h1>Welcome to the OHAMA-PIOS wiki!</h1>

<h2>Temperature test:</h2>

To start working orderly in the project, we need to 
1. set up Raspberry pi.<br>
2. make a script and write codes.<br> 
3. run it.<br>

We have already done the previous procedures after that we connected a temperature sensor to the raspberry pi and wrote some codes relating to that after importing senseHat and datetime, for example <b> sense_data.append("%.2f" % sense.get_temperature()) </b> . Thus, we checked out temperature, humidity and pressure. 

<h3>Installing plotly:</h3>

We install plot.ly for having the possibility to run a local server that can show us a web interface, this will allow us to present that sensor data.

```sh
sudo pip install plotly
```

<h3>Installing dash libraries:</h3>
After installing plot.ly, one need to install some libraries in order to import and use them.

```sh
pip install dash-core-components
```
