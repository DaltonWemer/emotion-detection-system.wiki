





Project Charter
Emotion Detection from Short Voice Commands

Introduction to Software Engineering - CSC 450 FA21 
September 6th, 2021

Team Information

©Name
Email Address
Brendan Beck
brendan2040@live.missouristate.edu
Maria Harrison
maria68@live.missouristate.edu
Caleb Alexander
alexander1408@live.missouristate.edu
Dalton Wemer
dalton001@live.missouristate.edu
Samuel McArthur 
mcarthur322@live.missouristate.edu
Seth Swango
swango045@live.missouristate.edu


Document Versioning

Version
Issue Date
Changes
0.1
Aug. 29th, 2021
Document creation and template adoption.
0.2
Aug. 31st, 2021
Work on header content has begun.
0.3
Sept. 3rd, 2021
All header content completed; Revision stage started.
0.4
Sept. 4th, 2021
Revisions completed; Minor formatting adjustments.
0.5 (Current)
Sept. 5th, 2021
Document submitted; Awaiting feedback from Dr. Iqbal and Mr. Nack.


Table of Contents

1	Business Case
1.1	Project Description	
1.2	Motivation	
1.3	Objectives and Outcomes
1.4	Stakeholder Benefits
2	Project Scope
2.1	Tentative Functionalities	
2.2	Development and Deployment Technology Stack	
2.3	Expected Deliverables	
2.4	Acceptance Criteria	
2.4.1	Project Charter
2.4.2	Software Requirements Specification
2.4.3	Software Design Document
2.4.4	Research Report
2.4.5	Audio Files
2.4.6	Source Code
2.4.7	Project Documentation
2.5	Assumptions, Constraints, and Risks
2.5.1	Assumptions
2.5.2	Constraints
2.5.3	Risks
3	Project Organization and Stakeholder Communication Plan
3.1	Duration and Tentative Deadlines	
3.2	Related Budget with Justification
3.2.1	Overview of Costs
3.2.2	Hardware
3.2.3	Hosting Services
3.3	Communication Plan
3.3.1	Standups
3.3.2	Sprint Planning and Retrospectives
3.3.3	Non-Ceremony Communication
3.3.4	Task Delegation
3.3.5	Communication with the Stakeholder
3.3.6	Conflict Resolution


1 Business Case

1.1 Project Description

Existing technology can accurately estimate the emotions of an individual using audio datasets of human conversations. These datasets can be advantageous as they provide both sonic and contextual data that can be used for analysis. However, it is not practical to use human conversations as datasets for detecting emotions; Most human exchanges with technology are not conversations. Instead, they are short voice commands, typically consisting of 2-6 words, that lack the contextual depth of human conversations.

This project involves creating a standalone program that can accurately detect the emotions of an individual in real-time solely from a 2-6 word long voice command that would be given to a smart home device (e.g., Google Home or Amazon Echo). This program will use the recording hardware of its host machine to retrieve the short voice command from the user. Then, this voice recording will be analyzed using machine learning to determine the emotion of the user. The program will output one of the following emotions based on the analysis of the user's voice recording: normal, happy, angry, sad, or fear. 

1.2 Motivation

The popularity of emotion detection technology is increasing with the rise of wearable devices, smartphones, and the adoption of audio and video recording capabilities in everyday technology. In fact, a report published by Allied Market Research projects that the emotion detection and recognition (EDR) market will reach $33.9 billion by 2023. This high market projection is due to the versatility of emotion detection technology, especially in existing products. 

Integrating real-time emotion detection from short voice commands in existing products can improve product quality management. Using emotion detection, quality management teams can streamline feedback collection by analyzing the changes in customers' emotions while they are interacting with a product. For example, EDR data from short voice commands may show that the majority of customers expressed confusion or anger while interacting with a new feature. The developers who implemented this new feature can make changes accordingly and see if the customer experience is improving in real-time. 

Our proposed project has a wide domain of uses beyond product quality management. For example, healthcare professionals could use EDR data to improve the diagnosis of mental health issues and monitor the pain levels of patients undergoing treatment in real-time. This project could also benefit educators by improving the learning process for students; Content difficulty can be adjusted in real-time based on the behavior of students.
1.3 Objectives and Outcomes


The main objective is to create a program that detects the user's emotion after they provide a smart home speech command that is 2-6 words long. It is crucial that we design this project such that it can be integrated into any existing technology that has an adaptable or onboard microphone, such as a smart home device or an automobile that contains a voice command system. In doing so, we can maximize the utility of this product so it does not have to be developed and trained for each individual product that wants to use our EDR system. 

Additionally, our program is expected to have an average accuracy rate and return time comparable to other speech emotion recognition research projects, regardless if it utilizes short voice commands or human conversations to make emotion estimates. Using short voice commands as the basis for emotion recognition increases the versatility of the product; having to digest longer human conversations is not practical for smart home systems. Considering how popular voice command systems (e.g. Google Home or Siri) have relatively fast return times for their commands, it is expected that our system will need to rival these return times. Below is a brief description of the accuracy rates and return times of a similar research project to provide insight into the current environment.  

Members of the Royal Melbourne Institute of Technology’s School of Engineering and Australia’s Department of Defence-Defence Science Technology Group conducted a research project examining the accuracy of speech emotion recognition with reduced speech bandwidth factors. Their project utilized Berlin’s Emotional Speech Database (EMO-DB) for the dataset in all of their experiments. This database consists of audio including 7 emotions by 10 voice actors, all of whom spoke fluent German. The data was also created by speaking full sentences too. In their first experiment, they created a baseline for speech emotion recognition. The highest average accuracy rate from their model was 80.5% (weighted). In their fifth experiment, they determined the efficiency of their program in real-time utilization, by calculating the generation time. Based on the data created from experiments 1-4, their model averaged a return time of 1.033–1.026 seconds. 

1.4 Stakeholder Benefits

The stakeholder will receive a machine learning model that has the ability to identify human emotion up to a certain confidence level. The model creates opportunities to be used in proprietary services for IoT smart home devices. Additionally, the final product will be modular, allowing for licensing in applications outside of the realm of IoT home devices. Examples of these applications include targeted advertising based on emotion, user experience testing, and assisted medical diagnosis. 

In addition to the final program, the stakeholder will receive multiple documents outlining the design and research throughout the development lifecycle (more details about these deliverables can be found in Section 2.3). These documents will provide insight into our successes and failures encountered when trying to solve the problem. From here, the stakeholder can decide to expand on our research or attempt a different type of solution. Future groups working on this problem under the stakeholder's leadership will be able to learn from our approach to potentially make a more optimized, accurate system. 

2 Project Scope

2.1 Tentative Functionalities

This application will accept a short audio file of 2-6 spoken words from the user. Then, the emotion of the user will be estimated based on the audio file provided. Achieving this goal requires several sub-functions. 

First, the application must include tools to record human speech. For our purposes, the application utilizes the microphone of a personal computer. As we will likely implement the user interface in the form of a web application as an extended feature, we will gain access to the microphone through the web browser. The user will be able to trigger the start and end of the recording via the user interface. The software component that encompasses the UI will also be able to store this audio clip in a particular location. 

Now that the short audio clip is stored in a specific location, the software will be in a state to begin the classification process. Post-processing on the audio before classification may not be necessary. However, this may be implemented to reduce background noise in hopes of improving classification. After post-processing is complete, or in the case that it is not required, the classification system will take the audio file and transform this into a two-dimensional image that represents the audio data. 

Once the audio has been visualized in a standard image format, this image will be passed to a trained neural network built for image recognition. During this step, other image processing may occur to emphasize emotional information and optimize the image for neural network recognition. This neural network will then return a confidence interval that represents the emotion (normal, happy, angry, sad, or fearful) associated with the user-provided speech. 

Finally, after classification is complete, the name of the emotion corresponding with the highest confidence interval classification will be displayed. The application will presumably log additional details such as date, time, audio data, the image representation of the audio data, and classification details. After the logs have been created and the information has been returned to the user, the application will be programmed to take the necessary steps such that it will be ready to be run again.
 
2.2 Development and Deployment Technology Stack

While exploring potential development and deployment technology stacks for our solution, we focused on the following criteria: speed of development such that iteration on the solution can be performed quickly, support for modern and extensible machine learning libraries, and affordability.

As a primary development language, we will use a recent version of Python as it is widely supported for machine learning. We are interested in considering one of two contender machine learning libraries: PyTorch and TensorFlow. In support of the neural network libraries, we may use Scipy, Matplotlib, Numpy, Pandas, and Librosa to manipulate the sound data and turn it into an image. As an extended feature, we may create a graphical user interface. In doing so, we will utilize the Python Django web framework. This framework is modern and allows for a clean, pragmatic design. It will allow for appropriate separation from the classification module.

As the application will need long-term storage of various data, we will utilize a backend database. In the interest of focusing maximum resources on the classification problem, the use of a lightweight and simple database such as SQLite will be preferable. 

This web application will need to be exposed to the outside network without compromising security. To do this, we will utilize an open-source Apache Tomcat server running on the same machine alongside the application. Finally, the web application will need hardware to run on. Ubuntu Linux Virtual Machines are straightforward in their configuration, are reliable, and are commonly found in an enterprise environment. Alternatively, we are also exploring the possibilities of running the web application on a hosting service such as Microsoft Azure. 

2.3 Expected Deliverables

The table below briefly describes all of the deliverables that the stakeholder(s) will receive after the project is completing and the final demonstration is given. The tentative date for delivery of all these items to the stakeholder is December 13th, 2021. 

Deliverable
Description
Project Charter
This document outlines the project and its objectives, outcomes, and deliverables at a high level. 
Software Requirements Specification
Outlines the function and non-functional requirements as well as the constraints on the project. 
Software Design Document
This document will explain the “how” of the Software Requirements Specification. It will go into more detail on the expected functionality of the project as well as the technology used to implement it.
Research Report
Contain documentation of the research and development of the project. Additionally, it will contain data on how the machine learning model performed throughout the development lifecycle.
Audio Files
All of the audio files used to train the machine learning model.
Source Code
All of the source code for the project, including APIs and front-end markup, stylesheets, and additional files.
Project Documentation
Consists of all documentation needed for a new user to understand how to interact with and further develop these executables.


2.4 Acceptance Criteria

All of the deliverables have been briefly introduced in the previous section. Before these items are delivered to the stakeholder, they must satisfy numerous requirements which are explained in the subheadings below. It is important to note that the acceptance criteria are tentative; Requirements for each deliverable may be added or removed as the development lifecycle unfolds. 

2.4.1 Project Charter

	The project charter serves as a document to introduce the project to the stakeholders and team members. Any external individual should be able to read the project charter and understand the given problem and team expectations at a high level. The project charter needs to provide stakeholders with information on the deliverables they will receive by the completion of the project. Additionally, the document must provide information on how the team will communicate with each other and with the stakeholders as development on the project progresses. This document must not include strict requirements or design information as this information will be covered in future documents. The stakeholder may raise issues or ask for further clarification on the project charter if he or she deems the document unsatisfactory. 

2.4.2 Software Requirements Specification

	The SRS (software requirements specification) document will provide all of the functional and non-functional requirements of the project; These requirements will be used to facilitate the agile process during the development lifecycle of the project. An engineer should be able to design and implement the project after reading all of the background information and requirements provided in the SRS. Each requirement written in the SRS must be uniquely identifiable and properly written. A requirement that is ambiguous or untraceable is not a correctly written requirement. Furthermore, any constraints on the project will be outlined in the SRS. These constraints will take into account things such as any standards in effect, necessary implementation languages, database integrity policies, resource limits, and any other applicable constraint that may affect the project’s delivery.

2.4.3 Software Design Document

The SDD (software design document) is a report that explains how a piece of software will be developed to meet its technical requirements. This document should include details regarding the system overview; assumptions and dependencies; general constraints; goals and guidelines; development methods; and system architecture. It is imperative to write this document in detail to prevent a misunderstanding of expectations between the engineer(s) and the stakeholders. 



2.4.4 Research Report

A research report should serve as an educational summary of a research project and is oftentimes published online to scholarly sites. It is crucial that the research report for this project is written in an IEEE style for the stakeholder. All methods used in the project to solve the problem must be discussed. For example, an approach that resulted in an increase or decrease in emotion detection accuracy would need to be thoroughly explained. The research report needs to be written such that someone could replicate the team's work done to address the problem. 

2.4.5 Audio Files

All of the audio files used to train the system will need to be archived and delivered to the stakeholder. Every audio file must be stored as an operating system-independent WAV file. To make these numerous files easy to navigate, they will need to be stored in an organized hierarchy sorted by the spoken command and emotion. 

2.4.6 Source Code

	All of the source code needed to compile the program will be stored inside of a GitHub repository that must be accessible to the team and the stakeholders. An additional tentative deliverable along with the source code is the compiled source code in an executable binary file (e.g., .exe or .app). 

2.4.7 Project Documentation

For every requirement or non-functional requirement that is completed with the program, the person completing that task should write documentation about the feature. This documentation should allow the stakeholder or a new person working on the project to understand how the new feature works. Eventually, at the end of the development lifecycle, these documents will be consolidated and delivered to the stakeholders and members involved with the project. 

2.5 Assumptions, Constraints, and Risks

2.5.1 Assumptions 

	The usefulness of this application carries a handful of assumptions. If the application is implemented or utilized in a manner that is outside the following assumptions, then we cannot expect to see the behavior or benefit we have outlined. 

	Control assumptions capture our expected control flow. All possible user interactions with the software should be analyzed; both expected and unexpected user behaviors predicted in that analysis should be documented. It is assumed that the software control flow can be built such that most of these predicted states and interactions leave the software in a known and handled state. When designing the control flow we assume the following conditions. First, only one user will utilize the system concurrently. This will prevent control flow collisions that would be inevitable in a system not intended to serve multiple users at once. Second, we surmise that our interface will be intuitive enough that users only click buttons as intended, do not intentionally use the interface incorrectly, and do not try to exploit the interface to create unintended behavior. This assumption will impact control flow but is also an assumption of usage. 

	We are assuming that the application will be accessed from a modern web browser or operating system by those who can read English or have adequate translation tools. The user should have access to a microphone and the program should have permission to access that microphone. Additionally, we assume all of the above can be completed by the user with no training or guidance provided alongside the software.

A critical assumption is that the user will only try to submit 2-6 word utterances that are spoken in English with a reasonable amount of background noise. The 2-6 word utterances should be made genuinely and not in an attempt to evade classification, and should come from a predefined list of commands. We assume that emotional expressions conjured for training will be similar enough to genuine human expression. We assume all commands to be classified can be stated in less than five seconds and that the software should not be trained to handle clips longer than this. 

2.5.2 Constraints 

First, our solution is constrained by university and research-related policy. The project timeline will not allow for us to get the required approval from the university to take voice samples from outside of our group. For this reason, we are constrained to internally training the neural network. We are also constrained by the fact that we will have to train the model on recordings produced by acting rather than genuine human expressions. 

At the intersection of budget and policy, we find another constraint: the availability of software that is licensed for our users without restriction. We will be limited to open-source libraries and artifacts created by our group. It is likely out of the question to purchase any products to create our solution other than an affordable cloud-based virtual machine to host our web app upon. In addition to being limited on what software we can purchase to solve this problem, we are also limited in terms of what equipment we may use to develop this solution. It is reasonable that no student should be required to purchase development tools such as IDEs or personal computers solely for this project. Almost all development needs should be able to be met for free or with existing resources.

A further policy constraint relates to a constraint on the size of the team. The policy is related to academic integrity. This group project has been assigned to the group of six individuals listed on the cover page of this document. Completion of the project with appreciable assistance from anyone outside the group other than Dr. Iqbal and his assistants would be deemed academically dishonest.

Finally, we are limited by the current paradigm of technology. The stakeholder benefits would not be accomplished if this solution did not utilize mainstream and widely supported technologies. By building the application as a web application, we democratize access to it. Additionally, by building a web application able to serve HTTP requests, we can quite easily abstract the functionality of the application to service headless API requests. This allows for easy integration as devices capable of making and receiving HTTP requests are pervasive in modern society.

2.5.3 Risks 

Confidence intervals during public use may be affected as training data can only be sourced from the team members. This may limit the software’s ability to determine emotion in situations where dialects or accents differ from the training data. Additional risks are introduced depending on the microphone used for training the system. If a microphone of exceedingly low or high quality is used for training, this may affect the accuracy during deployment depending on the quality of the user's microphone. 

There are many ethical risks involved with deploying EDR technology. Analyzing the user's speech data could be interpreted as an invasion of privacy if there is not explicit consent from the user. Depending on what environment this system is deployed in, overreliance on the program's estimates could have serious consequences. For example, if this system were to be used in the healthcare industry, then healthcare professionals should never solely rely on this system for diagnosis or utilize this system in emergency situations.

3 Project Organization and Stakeholder Communication Plan

3.1 Duration and Tentative Deadlines

Development of the project will consist of planning, requirements analysis, design, implementation, testing, and subsequent maintenance, all of which will last 14 weeks, spanning from August 30th until December 6th. Tentative deadlines for these components of the project are in the figure below.
	
©Deadline
Item
September 1
The team will meet with the customer(s) to determine product requirements.
September 13
The software requirements specification document will be complete.
September 27
Software requirements specification, project plans, and organization will be complete and ready for demonstration.
October 6
The high-level design document will be complete.
October 13
The system model for the program will be demonstrated.
October 31
Version control repository will be available online.
November 1
Development will have begun on the project.
November 29
The team will meet 1-on-1 with the customer for a project demonstration.
December 13
The final project demonstration and presentation will be completed; All deliverables will be given to the customer. 


3.2 Related Budget with Justification

3.2.1 Overview of Costs

The costs associated with the project come with providing an interface that the user will interact with. We will use one of two options: until the software is scaled to a smart home device, a prototypal hardware interface will be used to record audio and send data to the model. Alternatively, the program may be hosted entirely online, where the user will interact with the program via a portal on the internet. Recording devices and software are not included in the budget as the team already has everything required to record and analyze audio.

3.2.2 Hardware

The proposed hardware device is the latest Raspberry Pi 4 Model B. It does not ship with a power supply, so this will also be needed. The team members already have access to all additional material including USB cables to connect to a computer.

Item
Price
Location Found
Raspberry Pi 4 Model B, 4GB RAM
~$65.00
Link (https://thepihut.com/products/raspberry-pi-4-model-b?variant=20064052740158)
Official US Raspberry Pi 4 Power Supply (5.1V 3A)
~$9.00
Link (https://thepihut.com/products/raspberry-pi-psu-us?src=raspberrypi)


3.2.3 Hosting Services

	The alternative option would be for the user to interact with the program via a web application. This cuts down the need for the end-user to have the additional hardware on their end and makes the program accessible from the internet. These are a few of the options for web hosting and their associated cost estimates.


Item
Price
Location Found
Amazon EC2 Hosting
~$0.0093/hr - $0.48/hr
Link (https://aws.amazon.com/ec2/pricing/on-demand/)
Linode Hosting
~$0.045/hr and up
Link (https://www.linode.com/pricing/)
Azure Hosting
~$0.013/hr - $0.40/hr
Link (https://azure.microsoft.com/en-us/pricing/details/app-service/linux/)


3.3 Communication Plan

3.3.1 Standups

We plan to host a brief standup meeting 2-3 times a week with proper SCRUM procedure. The goal of this stand-up is to address the work we did after the previous meeting, the work we plan to do before the next meeting, and any blockers that could prevent us from making progress on our current tasks. The meeting should not be more than 15-20 minutes and should be concise to ensure that all developers have the resources they need to continue making progress on the application. The delivery of this meeting will be on our team’s standup voice channel in our private discord. Stand-ups should be relevant for all individuals involved; If two or more people need to have a specific conversion over a topic that does not directly involve everyone on the team, they should move the conversion to a direct conversation after standup.

3.3.2 Sprint Planning and Retrospectives

At the end of each sprint, we will have a meeting that should be around an hour long. The goal of this meeting is to document all of the things that we completed last week. We will discuss team strengths, team weaknesses, and hold-ups that are preventing task completion. If any task did not get completed in time, we will discuss why it did not get completed and how we can create a realistic completion timeframe for that task. Lastly, we will discuss what tasks should be completed before the next sprint and assign them to the proper team members. This meeting will be hosted in our Spring Planning/Retro channel in Discord. 

3.3.3 Non-Ceremony Communication

There will be times where the team will need to communicate outside of scheduled meetings. The team member is encouraged to send a message in the general chat of our Discord server and tag everyone. Following this procedure ensures that we all get notified and can assist the team member. General is a place where the team can brainstorm ideas for the project. Having this constant feedback between our scrum ceremonies loop can strengthen the team's cohesion.

3.3.4 Task Delegation

All informal chats and meetings will be done on Discord. However, when it comes to holding each other accountable to tasks, we will use Trello to document progress. Each task will be assigned to only one individual; This is done to eliminate any confusion regarding who is supposed to complete a task. We will encourage frequent commenting on all active tasks in order keep to the team informed. Members of the group will be encouraged to enable notifications on their mobile devices to be notified when a task gets updated.

3.3.5 Communication with the Stakeholder

All text communication with the stakeholder will be done over university email. We will CC every member of the team to increase cohesion and eliminate the likelihood of the same question being asked multiple times. As for video communications with the stakeholder, the team is open to using a variety of platforms, such as Microsoft Teams, Skype, or Zoom. 

3.3.6 Conflict Resolution 

Members of the team are encouraged to politely voice their opinions and challenge ideas to ensure the best output. In the event that there is a disagreement, team members can vote for their favorite idea or combine proposed ideas in the brainstorming Discord channel. If a serious issue occurs within the team that endangers a team member or blocks the completion of the project, then the team will contact Dr. Iqbal for advice to ensure that the situation is professionally and cordially addressed. Aggressive confrontation will only make the issue worse. 

