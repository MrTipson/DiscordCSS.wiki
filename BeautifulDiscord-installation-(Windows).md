This guide shows you how to get everything ready, so you can edit the CSS in your discord client (not the browser).
The images aren't integral to the guide but can provide extra clarity if needed.

The non-pip way might be the easier one to do, at least from my experience.

### Python installation (if you don't have it yet)

Open the Microsoft store from the windows search menu and search for **python**.
([image](https://camo.githubusercontent.com/1d47fc80549e0b194041aeb75402a7ef5852e810/68747470733a2f2f692e696d6775722e636f6d2f68434673574c582e706e67)).
In the search results, choose one of the python versions to download ([image](https://camo.githubusercontent.com/b62a3f95f146eb0c84a6e84b260600054609f504/68747470733a2f2f692e696d6775722e636f6d2f5771486e57396a2e706e67)).

## Download

The python script used to inject CSS is called **BeautifulDiscord**. If you wish, you can check out more info on what it offers on their from [GitHub](https://github.com/leovoel/BeautifulDiscord) page.

<details>
<summary>The pip way</summary>

> Open the console or powershell ([image](https://camo.githubusercontent.com/16ab540c814e9540c1d9a6685c51c15d1daae9e2/68747470733a2f2f692e696d6775722e636f6d2f6a36754266464e2e706e67)), 
>  type/paste in the following command:\
> `python3 -m pip install -U https://github.com/leovoel/BeautifulDiscord/archive/master.zip`\
> and execute it (press enter) ([image](https://camo.githubusercontent.com/28a75f6315661195d4142a49be8f26973920c089/68747470733a2f2f696d6775722e636f6d2f353943537948622e706e67)).

> In order to use the script, you need to know **where** it was installed. You can do so in a few ways:
> - run the same command again, and the installer will tell you most of the path to where you want to go ([image](https://camo.githubusercontent.com/2e3daa1fa1bd54335d1651cc9040d4cfcde44820/68747470733a2f2f696d6775722e636f6d2f33324a65796e512e706e67))
> - find it within the directory its usually located in: 
>   1. open **%localappdata%** ([image](https://camo.githubusercontent.com/0303b864238b95d489d8e4113c8a86637fba9f23/68747470733a2f2f696d6775722e636f6d2f52316b693677772e706e67))
>   2. and search for **beautifuldiscord** with explorer ([image](https://camo.githubusercontent.com/91cd7aa63866c4bc90729f50ab13dff5f02b4404/68747470733a2f2f696d6775722e636f6d2f455776727a74722e706e67))
> - anything else your heart desires

> *from the search bar you can open the containing folder by right clicking the file ([image](https://camo.githubusercontent.com/38c1383399e0fca53071d24e29af915c5ffcc40f/68747470733a2f2f696d6775722e636f6d2f503234707669302e706e67))*\
> *sometimes the script is globally available

> Now open a terminal window in that directory.
</details>

<details>
<summary>The other pip way</summary>

> Install psutil (`pip install psutil`)

> Download the latest version of the beautifuldiscord repository ([link](https://github.com/leovoel/BeautifulDiscord/archive/master.zip)).
> Extract the contents into a folder (which can be deleted afterwards).

> Now open a terminal window in that directory.

> **note**: Script execution is very simmilar, the only difference is that instead of\
> ```beautifuldiscord```, it needs to be ```python -m beautifuldiscord```.
</details>

Opening a terminal in a given directory is done by:
- selecting **all the text** in the **address bar**, typing **cmd** and pressing **enter** ([image](https://camo.githubusercontent.com/6bad2404603290fa33c7cc720b0066310dfcaeeb/68747470733a2f2f696d6775722e636f6d2f33736c736d6c672e706e67))
- opening the terminal and writing `cd` followed by the path to the folder (example: `cd C:\Users\MrTipson\Desktop`)\
*having spaces in the path makes it so you have to surround the path with "* (example `cd "C:\something with spaces\etc\"`)
## Execution

**Every time** you run the script, Discord **has** to be open. The script will also close and relaunch discord.

`beautifuldiscord`\
By default, the css file will end up within the discord installation\
example: [image](https://camo.githubusercontent.com/d0e50c2f5815af6f8507b271f80318153841cf7c/68747470733a2f2f696d6775722e636f6d2f67756d6f4e694f2e706e67)\
*there are ways to make accessing the file easier (shortcut, some text editors)*

A **custom path** can be set with the --css flag\
`beautifuldiscord --css <path to the css file>`\
example: [image](https://camo.githubusercontent.com/007c12f21732116017416e8286ba467e52eb7c03/68747470733a2f2f696d6775722e636f6d2f4c6237476650382e706e67)\
*be careful - moving/deleting/renaming the file will disable the css*

Every time the file is edited, you will have to log in again the next time Discord is opened.

## Extra

#### Changing the file path

Open the discord console (`Ctrl + Shift + I` while in discord) and use the command\
`window.applyAndWatchCSS("<path to file>")`\
where the path is formatted with double slashes (example: `C:\\Users\\MrTipson\\Desktop\\file.css`)

#### Removing the injection

In the same way you started the beautifuldiscord script, run\
`beautifuldiscord --revert`\
Discord won't relaunch automatically after doing this.