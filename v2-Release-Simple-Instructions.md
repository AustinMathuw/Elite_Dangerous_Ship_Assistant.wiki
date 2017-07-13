# Introduction
Have you ever played a game, perhaps a virtual reality game, and wondered, "What if I could use my voice as my controller?"

That question inspired my idea to implement Alexa into my space ship in Elite Dangerous, an exploration, trading, and combat game, in which you can explore the Milky Way Galaxy on a galactic scale.

![Elite Dangerous Screenshot](https://hackster.imgix.net/uploads/attachments/237386/FxyuAb2PTu59FGP2Uuvi.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

When I first researched this question, I found that Elite Dangerous did have a way to control your spaceship with your voice. It was a third party product that was essentially voice recognition software that would respond to you by selecting a random sound file and simulated a key press to operate a specific function on your ship. I personally found this very limiting, because this did not actually allow you to talk to your ship. I wanted the functionality to ask where I was in space and actually get a response back, and, after more research, I found that there was not a way to do this yet.

Being a 16 year old gamer with experience with Alexa, I knew that I would love some sort of interactive voice implementation.

So I created one...

## Part 1: Alexa Skill
My Alexa skill was written in Node.js and is hosted on Amazon's Lambda web service. To open the skill, simply say "Alexa, open ship assistant." Alexa will send you a card on your Alexa app containing your session id. This id will need to be entered into the application on your computer later on. By asking the skill for help or referencing the Voice User Interface Diagram provided below, you should be able to navigate the skill with ease. When you give a command to Alexa, the request is sent through a PubNub virtual device and this is where the communication between the skill and their computer takes place.

![Alexa VUI](https://hackster.imgix.net/uploads/attachments/238136/edrCspLdsHVQ7TkofZVg.png?auto=compress%2Cformat&w=680&h=510&fit=max)

The two APIs at work in my skill are as follows:

* Custom Ship Command and Information API
* Elite Dangerous Star Map (EDSM)

The Custom Ship Command and Information API is an add on to the event logging API that was introduced in the Horizons 2.2: Engineers update for Elite Dangerous. It was created by the game developers to enable 3rd party developers to make projects that extend the game. I extended the API to pack the user's in-game information from the Elite Dangerous user event log and send it to my skill for Alexa to read. It is also used to receive all incoming commands from my skill for specific ship functions.

The Elite Dangerous Star Map is a public API that is maintained by fans of Elite Dangerous. It features detailed information on every known star system in the game. For instance, if I query for Sol (our Sun), I will get population, government, economy status, and more information that is useful for users.

### How to set up:

1.) Enable [my published skill](http://alexa.amazon.com/spa/index.html#skills/dp/B01NA9AJES/?ref=skill_dsk_skb_sr_0) for use with your Alexa enabled device.

2.) You may now see if the skill is enabled by saying, "open ship assistant".

3.) After the skill is enabled, you can move on to the Computer Application set up.

## Part 2: Computer Application
In order for Alexa to be able to send commands and receive information, I needed to create a way to bridge the game to my skill. To act as the bridge, I made a Windows C# Console Application that serves two functions: to build the ship information JSON message and to send key presses to the game from the commands JSON message received from Alexa. My program takes these logs, reads all of the events, builds a ship information JSON message, and sends to Alexa. This program also reads the commands message sent from Alexa and associates the commands to specific sequences of virtual key presses that are sent to the game to carry out functions in-game.

### How to set up:

_Simple:_

1.) Download my release folder [here](https://github.com/AustinMathuw/Elite_Dangerous_Ship_Assistant/releases/download/2.0/Simple_Install.zip) and extract.

2.) Double-click the "setup" application.

3.) When the confirmation message appears, click "Install".

**Note:** A popup window may appear saying "Windows protected your PC". If this happens, click "More Info", then click "Run anyway".

4.) After the installation completes, the application should open.

Well done! You have finished setting up the entire project. You can now open the Windows C# Console Application and input your session ID when prompted. You can also start your game and enjoy using Alexa with Elite Dangerous. If you need to configure your keybindings, you should continue to part 3.

## Part 3: Configuring Elite Dangerous
The last step that you need to do is set Elite Dangerous's keybindings. I used the same keybindings as the HCS VoicePacks, so if you have used any of their packs before, you can use your previous keybindings, or you can refer to the following video to set your keybindings.

[HCS Keybindings Video](https://youtu.be/ms3bL1wBBFg)

Video Credit: HCS VoicePacks LTD
If you want to use your own keybindings, then you can edit the "Program.cs" file in the Console Application (Part 2.2 Advanced Method).

## Additional Information
My project is not endorsed by Frontier Developments PLC, Elite Dangerous, or HCS VoicePacks LTD.