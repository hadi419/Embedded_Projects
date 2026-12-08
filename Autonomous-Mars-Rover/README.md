# Engineering Design Project MARS Rover

## Project Description

The aim of the Mars Rover Project as outlined by our organisers is as 
follows: “To design and build an autonomous rover system that could be used in a remote location without direct supervision. The rover will have a processing unit that is capable to receive movement commands and send status data. In doing this it needs to detect and avoid obstacles in its working area. Over time the rover should be able to build a map of its local working area (including those obstacles) on an offsite data store. A charging station will be also designed and implemented to charge the batteries used to power up the rover."

To fulfil this broad goal, the design and development of the rover is separated into 
six distinct subsystems: **Command, Control, Drive, Energy, Integration and Vision**. These modules will work semi-independently to 
achieve the functional requirements as defined by the problem and 
eventually integrate their findings and goals to achieve the goals set out by the specification 
at hand. We will work under the main consideration that our rover is meant 
to be a proof of concept for one that could function on Mars. This folder 
contains the design process for the rover, how it was implemented and challenges that were faced. 
The diagram belows shows a high level overview of the design, including the main hardware components and the connections between subsystems. 

![Structrual Design](./report/images/Structural_Diagram.png)

A short demonstration of the Rover working is also shown in the video.