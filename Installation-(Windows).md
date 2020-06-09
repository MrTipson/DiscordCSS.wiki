Here i will (hopefully) show you how to get everything ready, so you can edit the CSS in your discord client.
I will link to some images, which may help you if you dont know exactly what to do but i'll try to do my best to explain it clearly in text.

### Python installation (if you don't have it yet)
Open the Microsoft store from the windows search menu and search for **python**
([image](https://camo.githubusercontent.com/1d47fc80549e0b194041aeb75402a7ef5852e810/68747470733a2f2f692e696d6775722e636f6d2f68434673574c582e706e67)).
In the results you'll get some recent versions, which you click on and then download ([image](https://camo.githubusercontent.com/b62a3f95f146eb0c84a6e84b260600054609f504/68747470733a2f2f692e696d6775722e636f6d2f5771486e57396a2e706e67)).

## BeautifulDiscord
We're using the BeautifulDiscord python script from [GitHub](https://github.com/leovoel/BeautifulDiscord). If you wish, you can check out more info on what it offers there, but ill be going through just what we need.

### Download
Firstly we open the console or powershell ([image](https://camo.githubusercontent.com/16ab540c814e9540c1d9a6685c51c15d1daae9e2/68747470733a2f2f692e696d6775722e636f6d2f6a36754266464e2e706e67)) 
and type/paste in the following command:\
`python3 -m pip install -U https://github.com/leovoel/BeautifulDiscord/archive/master.zip`\
and execute it (press enter). ([image](https://camo.githubusercontent.com/28a75f6315661195d4142a49be8f26973920c089/68747470733a2f2f696d6775722e636f6d2f353943537948622e706e67))

*if you use python and care about your global package space do whatever you need, i dont care so this is how it is*

In order to use the script, we need to know **where** it was installed. I propose finding it in one of these 2 ways:
- run the same command again, and the installer will tell you most of the path to where you want to go ([image](https://camo.githubusercontent.com/2e3daa1fa1bd54335d1651cc9040d4cfcde44820/68747470733a2f2f696d6775722e636f6d2f33324a65796e512e706e67))

- search for it within the directory its usually located in: 
  * search for **%localappdata%** ([image](https://camo.githubusercontent.com/0303b864238b95d489d8e4113c8a86637fba9f23/68747470733a2f2f696d6775722e636f6d2f52316b693677772e706e67))
  * and search for **beautifuldiscord** with explorer ([image](https://camo.githubusercontent.com/91cd7aa63866c4bc90729f50ab13dff5f02b4404/68747470733a2f2f696d6775722e636f6d2f455776727a74722e706e67))

### Execution
You could just double click and run it but we'll be doing it using the terminal:
- firstly open the scripts location ([image](https://camo.githubusercontent.com/38c1383399e0fca53071d24e29af915c5ffcc40f/68747470733a2f2f696d6775722e636f6d2f503234707669302e706e67))
- and then open the terminal by selecting **all the text** in the **address bar**, typing **cmd** and pressing **enter** ([image](https://camo.githubusercontent.com/6bad2404603290fa33c7cc720b0066310dfcaeeb/68747470733a2f2f696d6775722e636f6d2f33736c736d6c672e706e67))
- lastly we need to run the script; we can use the default path for our css file or set our own - this is up to you:
  * setting our own allows for easier access\
`beautifuldiscord --css <path to the css file>`\
example: [image](https://camo.githubusercontent.com/b9d90e30dead86091f3d13426f333adc20558a6c/68747470733a2f2f696d6775722e636f6d2f736b454b6f5a432e706e67)
  * using the default makes it so its logically placed within the discord installation, but it could be harder to access\
`beautifuldiscord`\
example: [image](https://camo.githubusercontent.com/aeafb97d2588fc0bc80d2f6e7614867ccc2ddb39/68747470733a2f2f696d6775722e636f6d2f616a535a5231662e706e67) - direct access to the file is always possible ([image](https://camo.githubusercontent.com/490ed96dfe24ccb642e88e20541906b7b62452f0/68747470733a2f2f696d6775722e636f6d2f5a77776c386b6b2e706e67))

They both work just the same: ([custom path](https://camo.githubusercontent.com/51fdad6ab0eba1480d28473972144771a1a7ad79/68747470733a2f2f696d6775722e636f6d2f70694e54475a732e706e67))
([default](https://camo.githubusercontent.com/7e3c32c564f1cf44524a55f2e20e9ba92086c9f8/68747470733a2f2f696d6775722e636f6d2f7253656b445a5a2e706e67))\
I use the default path, because my text editor remembers recent files so there is no need for accessibility. There is also the option of a shortcut.

## My stylesheets
Each of my stylesheets is modular, so you can pick and choose what you want. All that you need is the main one (**discord-custom.css**), which has all of the variables.

I will be trying to set up direct links to github but for now the stylesheets are:
- [`https://cdn.jsdelivr.net/gh/mrtipson/discordcss@master/theme.css`](https://cdn.jsdelivr.net/gh/mrtipson/discordcss@master/theme.css)
- [`https://cdn.jsdelivr.net/gh/mrtipson/discordcss@master/layout.css`](https://cdn.jsdelivr.net/gh/mrtipson/discordcss@master/theme.css)

*Modern browsers disallow opening links of files that are saved locally, so to use the css theme, you have to link to an externally hosted file (like what do with jsdeliver).*