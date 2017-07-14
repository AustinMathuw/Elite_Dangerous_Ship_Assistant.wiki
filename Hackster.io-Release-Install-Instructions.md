# v2 Update:
I have updated this project to version 2. Version 2 eliminates the need for the Universal Windows App, enabling the project to work on other versions of Windows. Simple install instructions for version 2 can be found [here](https://github.com/AustinMathuw/Elite_Dangerous_Ship_Assistant/wiki/v2-Release-Simple-Instructions).

# Introduction
Have you ever played a game, perhaps a virtual reality game, and wondered, "What if I could use my voice as my controller?"

That question inspired my idea to implement Alexa into my space ship in Elite Dangerous, an exploration, trading, and combat game, in which you can explore the Milky Way Galaxy on a galactic scale.

![Elite Dangerous Screenshot](https://hackster.imgix.net/uploads/attachments/237386/FxyuAb2PTu59FGP2Uuvi.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

When I first researched this question, I found that Elite Dangerous did have a way to control your spaceship with your voice. It was a third party product that was essentially voice recognition software that would respond to you by selecting a random sound file and simulated a key press to operate a specific function on your ship. I personally found this very limiting, because this did not actually allow you to talk to your ship. I wanted the functionality to ask where I was in space and actually get a response back, and, after more research, I found that there was not a way to do this yet.

Being a 16 year old gamer with experience with Alexa, I knew that I would love some sort of interactive voice implementation.

So I created one...

# How does my project work?
My project has 3 parts. As we go through each part, I will describe the part's processes and will give you a walk-through on how to construct each part. Please note that I have two creation methods, Simple and Advanced.

Simple is for those who what to run the skill without going in depth into the code. Advanced is for those who want to add on to the project and make it their own.

Let's begin!

## Part 1: Alexa Skill
My Alexa skill was written in Node.js and is hosted on Amazon's Lambda web service. To open the skill, simply say "Alexa, open ship assistant." Alexa will send you a card on your Alexa app containing your session id. This id will need to be entered into the application on your computer later on. By asking the skill for help or referencing the Voice User Interface Diagram provided below, you should be able to navigate the skill with ease. When you give a command to Alexa, the request is sent through a PubNub virtual device and this is where the communication between the skill and their computer takes place.

![Alexa VUI](https://hackster.imgix.net/uploads/attachments/238136/edrCspLdsHVQ7TkofZVg.png?auto=compress%2Cformat&w=680&h=510&fit=max)

The two APIs at work in my skill are as follows:

* Custom Ship Command and Information API
* Elite Dangerous Star Map (EDSM)

The Custom Ship Command and Information API is an add on to the event logging API that was introduced in the Horizons 2.2: Engineers update for Elite Dangerous. It was created by the game developers to enable 3rd party developers to make projects that extend the game. I extended the API to pack the user's in-game information from the Elite Dangerous user event log and send it to my skill for Alexa to read. It is also used to receive all incoming commands from my skill for specific ship functions.

The Elite Dangerous Star Map is a public API that is maintained by fans of Elite Dangerous. It features detailed information on every known star system in the game. For instance, if I query for Sol (our Sun), I will get population, government, economy status, and more information that is useful for users.

### How to set up:

_Simple:_

1.) Enable [my published skill](http://alexa.amazon.com/spa/index.html#skills/dp/B01NA9AJES/?ref=skill_dsk_skb_sr_0) for use with your Alexa enabled device.

2.) You may now see if the skill is enabled by saying, "open ship assistant".

3.) After the skill is enabled, you can move on to the Computer Application set up. Remember to follow the Simple creation method.

_Advanced:_

1.) Go to PubNub.com and create a profile.

2.) Add a new device.

![](https://hackster.imgix.net/uploads/attachments/237393/ghd05hM2tRZ4M7fqBuDo.png?auto=compress%2Cformat&w=680&h=510&fit=max)

3.) Click on your newly added device.

4.) Make note of both the Publish Key and Subscribe Key.

![](https://hackster.imgix.net/uploads/attachments/237397/ySp8Zpn7E0eRgGk8C7bR.png?auto=compress%2Cformat&w=680&h=510&fit=max)

5.) Create a [AWS](http://aws.amazon.com/) account.

6.) Navigate to the Lambda service.

7.) Create a new Lambda function.

![](https://hackster.imgix.net/uploads/attachments/225110/Capture.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

8.) Skip the next screen

![](https://hackster.imgix.net/uploads/attachments/225113/Capture1.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

9.) Select the gray box and pick "Alexa Skills Kit"

![](https://hackster.imgix.net/uploads/attachments/225111/Capture2.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

10.) Download my Git repository [here](https://github.com/AustinMathuw/Elite_Dangerous_Ship_Assistant/releases/tag/v1.0). Extract it, navigate to the "Alexa Skill" folder, then to the "Skill" folder.

11.) Edit the "index.js" file and find the line that defines "iotCloud". Copy your publish key and subscribe key into their respective definitions.

**Note:** If you do not want to have a randomly generated session ID, you can create a custom one by commenting out the line where "myChannel" is defined. You can then use the line above it as a template on how to define "myChannel" to a custom name. Remember this name, because you will need it when setting up the application on your computer.

![](https://hackster.imgix.net/uploads/attachments/237398/En4NwIE1C5RwUeDRTISN.png?auto=compress%2Cformat&w=680&h=510&fit=max)

12.) Select all of the contents of the "Skill" folder and send them to a compressed zip folder.

![](https://hackster.imgix.net/uploads/attachments/238937/mlfDHR9V5LRvMGECJVds.png?auto=compress%2Cformat&w=680&h=510&fit=max)

13.) Give it a name and description. Choose the Upload Zip option as the code entry type.

![](https://hackster.imgix.net/uploads/attachments/225114/3.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

14.) Navigate to your zip file and upload it to Lambda.

15.) Choose an existing role for the handler and select "lambda_basic_execution".

![](https://hackster.imgix.net/uploads/attachments/237416/aEaHHceDt4q1wCZoViWV.png?auto=compress%2Cformat&w=680&h=510&fit=max)

16.) Hit next.

![](https://hackster.imgix.net/uploads/attachments/225116/5.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

17.) Create function.

![](https://hackster.imgix.net/uploads/attachments/237419/slLTK0eIig0BP2zqS963.png?auto=compress%2Cformat&w=680&h=510&fit=max)

18.) Now, copy the ARN in the top right hand of the webpage. You will need this for the skill creation.

19.) Now go to [Amazon's Developer dashboard](http://developer.amazon.com/). Go to Alexa -> Alexa Skills Kit and create a new skill.

20.) Give your skill a name and an invocation name.

![](https://hackster.imgix.net/uploads/attachments/237438/A2lLpPKvBP0riYsh8vY0.png?auto=compress%2Cformat&w=680&h=510&fit=max)

21.) Navigate to the "Interaction Model" folder. Locate "utterances.txt", "intents.json", "LIST_OF_RANKS.txt", and "LIST_OF_SYSTEMS.txt".

![](https://hackster.imgix.net/uploads/attachments/237444/zttaSZFhgILxIyW7vCK1.png?auto=compress%2Cformat&w=680&h=510&fit=max)

21.) Add the custom slot types first (red), then get the intent schema and utterances and copy their contents into their respective text areas (yellow).

![](https://hackster.imgix.net/uploads/attachments/237427/Zi5SL3ITuSRN41pcXJSr.png?auto=compress%2Cformat&w=680&h=510&fit=max)

22.) Hit save and next. Enter you Lambda function's ARN and select Lambda function.

![](https://hackster.imgix.net/uploads/attachments/237439/OLC6AaNwFQBQcagYBeB4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

23.) Click next. Test the skill. You can either test from your device, or you can type in a command.

![](https://hackster.imgix.net/uploads/attachments/237441/7m36KaiBWgh1lcpM7rtG.png?auto=compress%2Cformat&w=680&h=510&fit=max)

Nice job! You created the skill! Now you can go to your Alexa-enabled device and open the the skill using its invocation name. If you want the published version, it's located [here](http://alexa.amazon.com/spa/index.html#skills/dp/B01NA9AJES/?ref=skill_dsk_skb_sr_0). After the skill has been tested, you may move on to the Computer Application set up. Remember to follow the advanced creation method.

## Part 2: Computer Application

**Note:** I have updated this project to version 2. Version 2 eliminates the need for the Universal Windows App, enabling the project to work on other versions of Windows. Simple install instructions for version 2 can be found [here](https://github.com/AustinMathuw/Elite_Dangerous_Ship_Assistant/wiki/v2-Release-Simple-Instructions).  If you do not wish to use version 2, this method will still work, but only for the Advanced set up method.

In order for Alexa to be able to send commands and receive information, I needed to create a way to bridge the game to my skill. My method of bridging depended on the creation of two programs that needed to be run on the user's Windows 10 computer. The next two sections describe each program and will guide you on how to get them working on your computer.


**Note:** You must have a computer running Windows 10 to continue and, if you intend on following the advanced creation method, you must also have Visual Studio 2015. You can download it here.

### Part 2.1: Alexa Communication Program
The first program that I made was a Windows Universal Application that serves two functions: to send ship information to Alexa and to receive incoming commands from Alexa. In order to send the ship information, the program publishes a JSON message, built from my second program, to the user's PubNub information channel. To receive information, the program calls into the user's PubNub command channel history, pull the most recent command from Alexa, and build a JSON file for my second program to read. Both of these functions act simultaneously, so my skill can run with minimal delay.

How to set up:

_Simple:_

1.) Download my Git repository here. Extract it, navigate to the "ComputerApp" folder, then to the "Simple Install" folder, and finally to the "Universal Windows App" folder.

2.) Double-click the "APPXBUNDLE" file.

![](https://hackster.imgix.net/uploads/attachments/238142/uEE6ntW2i7OGsR3pQzhY.png?auto=compress%2Cformat&w=680&h=510&fit=max)

3.) App Installer should open and ask you if you want to install "PubnubWindowsStore". Click install.

![](https://hackster.imgix.net/uploads/attachments/238144/fsjGr8yVoK2MiZdLhGjd.png?auto=compress%2Cformat&w=680&h=510&fit=max)

4.) When App Installer finishes installing the application, you will be able to start it by going searching for "Elite Dangerous Alexa Send".

![](https://hackster.imgix.net/uploads/attachments/238146/8fR5uEjsUo6jPyrH5jol.png?auto=compress%2Cformat&w=680&h=510&fit=max)

5.) When it starts, it will prompt you to enter your session id. This is the id Alexa will send to your Alexa App. Enter it and press the continue button.

![](https://hackster.imgix.net/uploads/attachments/238149/O3Mry46rrTMfD55252Mr.png?auto=compress%2Cformat&w=680&h=510&fit=max)

6.) After you get the program running, you can move on to the next part of the Computer Application set up. Remember to follow the Simple creation method.

_Advanced:_

1.) Download my Git repository here. Extract it, navigate to the "ComputerApp" folder, then to the "Advanced Install" folder.

2.) Double-click "ComputerApp.sln". Visual Studio should open.

3.) Both applications are in this solution. We are focusing on "PubnubWindowsStore". Right-click the project and make it the startup project.

![](https://hackster.imgix.net/uploads/attachments/238155/VWWQHOCZVgyonpmZ7GKL.png?auto=compress%2Cformat&w=680&h=510&fit=max)

4.) All of the functionality of this application are in the following files:

    PubnubDemoStart.xaml.cs
    PubnubOperation.xaml.cs

They can be found under their respective XAML files. Each file is commented, but if you have any specific questions, you can leave a comment below.

Double-click "PubnubDemoStart.xaml.cs"

![](https://hackster.imgix.net/uploads/attachments/238157/l8oYJtF9AxQYejpZJsHG.png?auto=compress%2Cformat&w=680&h=510&fit=max)

5.) If you are hosting your own version of the skill, enter your info in this file.

![](https://hackster.imgix.net/uploads/attachments/238158/1dB6OWSZZaK1EQYoFZG7.png?auto=compress%2Cformat&w=680&h=510&fit=max)

6.) Now you can click the debug button and run the program.

![](https://hackster.imgix.net/uploads/attachments/238174/zbnqqDr8e4b2IQiEp2sv.png?auto=compress%2Cformat&w=680&h=510&fit=max)

The debug button is located near the top of Visual Studio
Nice job! You created the first application! You may move on to the next part of the Computer Application set up. Remember to follow the advanced creation method.

### Part 2.2: Elite Dangerous Communication Program
The second program that I made was a Windows C# Console Application that also serves two functions: to build the ship information JSON message and to send key presses to the game from the commands JSON message recieved from Alexa. As I stated before, Elite Dangerous logs all user events into a log file in JSON format. My program takes these logs, reads all of the events, builds a ship information JSON message, and makes them available for my Windows Universal Application to send to Alexa. This program also reads the commands message from my Windows Universal Application and associates the commands to specific sequences of virtual key presses that are sent to the game to carry out function in-game.

*Note:* The Universal Windows App needs to be closed before moving on.

How to set up:

_Simple:_

1.) Navigate to the "ComputerApp" folder that you extracted earlier, then to the "Simple Install" folder, and finally to the "Console App" folder.

2.) Double-click the "setup" application.

![](https://hackster.imgix.net/uploads/attachments/238749/NvacRQJNpNFHKvleQXu7.png?auto=compress%2Cformat&w=680&h=510&fit=max)

3.) When the confirmation message appears, click "Install".

![](https://hackster.imgix.net/uploads/attachments/238750/z4Egmvu1hyQAE9xVVySY.png?auto=compress%2Cformat&w=680&h=510&fit=max)

4.) After the installation completes, you should see a black box, and, if you have Elite Dangerous Engineers update, there also may be some text as well.

![](https://hackster.imgix.net/uploads/attachments/238753/oadrYtjDwV6RAPBbgoDb.png?auto=compress%2Cformat&w=680&h=510&fit=max)

Well done! You have finished setting up the entire project. You can now open the Universal Windows Application and input your session ID when prompted. You can also start your game and enjoy using Alexa with Elite Dangerous. If you need to configure your keybindings, you should continue to part 3.

**Note:** When you want to start these programs, you must start the Console Application BEFORE you start the Universal Windows Application.

Advanced:

1.) Navigate to the "ComputerApp" folder that you extracted earlier, then to the "Advanced Install" folder.

2.) Double-click "ComputerApp.sln". Visual Studio should open.

3.) Both applications are in this solution. We are focusing on "eliteDtoAlexa". Right-click the project and make it the startup project.

![](https://hackster.imgix.net/uploads/attachments/238756/jXM7kruyhQyX0DoxrpKl.png?auto=compress%2Cformat&w=680&h=510&fit=max)

4.) All of the functionality of this application is in "Program.cs". This file is commented, but if you have any specific questions, you can leave a comment below.

Double-click "Program.cs".

![](https://hackster.imgix.net/uploads/attachments/238757/JQDOrWvoJwFk0R9J8Z9n.png?auto=compress%2Cformat&w=680&h=510&fit=max)

5.) Now you can click the start button and run the program.

![](https://hackster.imgix.net/uploads/attachments/238759/fDOzPzC5TyNdQOPQ7ztB.png?auto=compress%2Cformat&w=680&h=510&fit=max)

Well done! You have finished setting up the entire project. You can now open the Universal Windows Application and input your session ID when prompted. You can also start your game and enjoy using Alexa with Elite Dangerous. If you need to configure your keybindings, you should continue to part 3.

**Note:** When you want to start these programs, you must start the Console Application BEFORE you start the Universal Windows Application.

## Part 3: Configuring Elite Dangerous
The last step that you need to do is set Elite Dangerous's keybindings. I used the same keybindings as the HCS VoicePacks, so if you have used any of their packs before, you can use your previous keybindings, or you can refer to the following video to set your keybindings.

[HCS Keybinding Video](https://youtu.be/ms3bL1wBBFg)

Video Credit: HCS VoicePacks LTD
If you want to use your own keybindings, then you can edit the "Program.cs" file in the Console Application (Part 2.2 Advanced Method).

## Additional Information
My project is not endorsed by Frontier Developments PLC, Elite Dangerous, or HCS VoicePacks LTD.