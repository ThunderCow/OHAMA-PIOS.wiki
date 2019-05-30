# The process of breaking down the project and our thought processes

<h2>Introduction</h2>

Soon after having the task to develop an Open Source project, first, the group had a short meeting regarding different ideas we had in our mind prior to work actually on the project. After discussing, the group had decided to select a project that would help people in their daily lives. Basically, there are plenty of myths and lies about smart homes floating around which means smart homes are nothing more than gimmicks which are not always true. We thought that the project must be accessible for all the people rather than a specific group of people. By keeping in view this context we had decided to select the project based on monitoring and getting information about temperature, humidity, gas, and pressure in a very fashionable manner.

<h3> Choosing the project and suitable tools</h3>
<p>
As already explained why we had picked this project. There were reasons that how a project could be turned into a beneficial resource for the people. In the beginning, there were some difficulties to choose the right tools for doing this project. For instance, picking up a suitable programming language, a suitable dashboard to display the result, and which libraries would be easier and useful to develop the project as there are plenty of options available online. A practical example was we first picked <a href="https://github.com/nasa/openmct">OpenMCT</a> which is a control framework for visualizing data on desktop and mobile devices. when we started to work on it, our Raspberry Pi froze most of the times, and another thing was it required additional work to further convert your data into a compatible version for displaying the final result. Finally, after searching out an alternate of this as an Open Source software we chose "Plotly dash" dashboard. That was pretty good, easier to configure the libraries and completely compatible with our project work. Plotly dash is the most popular and productive "Open Source" framework for visualizing data. And most importantly <a href="https://plot.ly/products/dash/">Dash</a> is MIT licensed and offers a free version to work on a project.
</p>

<h3> Picking a version control</h3>
Prior to start working on the project, it needed to select an appropriate system for version control. The first obvious choice was Git, since the group members were familiar with due to working on previous courses we had taken. As far as Git platform is concerned, we picked up Github as a working platform for this project. Github is the most popular and very much integrated for most of the projects related to Open Source. We did not think much about choosing other platforms due to already familiarity with it. Although, there are some serious issues among the community using Github platform. As they 

<h3> Security and privacy</h3>
This was a aspect that was needed to be taken into consideration while going forward with the project. Who has access to the data? How would the data be stored? Should be have it push the data a cloud service?
We decided in this manner to keep it simple, and made it so the users can use the application offline. This ensures that unauthorized persons does not get access the data.
For the storing part, we needed up with storing the different sensor readings in a CVS file. This was so that we could make a historical presentation over a given time-period. 
As now, the project present only the current readings, one can however read the historical data in that CVS file.