## Implementations

There are two implementations currently:

**1. First implementation is standalone desktop application which is called "RQS"**

This program is used to find the requirements by parsing Excel files with requirements prepared in specific format in "real-time".

![Program main window](https://cloud.githubusercontent.com/assets/10548881/14222347/520b1d5a-f878-11e5-9ed1-39990dea36d5.jpg)
![Search bar](https://cloud.githubusercontent.com/assets/10548881/8934360/f3ad46de-354f-11e5-890d-9a05bd4c254e.jpg)
![Setup location of Excel files](https://cloud.githubusercontent.com/assets/10548881/8934365/f7cc3ffe-354f-11e5-85f9-067557864078.jpg)

**2. Second implementation is console program which is called "WebQA"**

This program is web server actually. It contains two parts:
* converter, to parse Excel files with requirements and prepare sqlite database for future use;
* web server, to interact with users via Web Browsers and provide web UI interface to interact with users to give them ability to perform searching the requirements.

![Running the server](https://cloud.githubusercontent.com/assets/10548881/8934372/fe5c8f72-354f-11e5-8b64-db993c200d33.png)
![Web UI](https://cloud.githubusercontent.com/assets/10548881/8934373/fe5fb9fe-354f-11e5-9a4f-2fcea1232450.png)

**3. Third implementation (which is in progress) is called "Fuse"**

This implementation is GUI app which provides all services together: system maintenance and administration, web server, api and so on.

![Fuse Development Strategy](https://cloud.githubusercontent.com/assets/10548881/10223804/9ca402fa-6863-11e5-8309-b488be0fd280.png)