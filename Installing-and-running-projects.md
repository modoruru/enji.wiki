Here's the improved documentation page with grammatical errors fixed while keeping "enji" lowercase throughout:

## Installing
The installation process is straightforward, so let's cover it quickly.

### Getting the project URL
First, you need to get your project file URL. Since your configuration is stored on GitHub, follow these steps:

1. Open the configuration file on GitHub
2. Click the _Raw_ button on the right side of the page
<img width="751" height="129" alt="image" src="https://github.com/user-attachments/assets/4802069f-5cd6-4e92-b89a-3880dc55543c" />

3. Copy the URL from your browser's address bar

### Creating a folder
Create a folder where you want to set up your installation, then place the enji jar file in it.

### Running enji
Start enji by running a command like this: `java -jar enji-1.0.jar install`

You will be prompted to paste the URL you copied in the first step. enji will then ask you to set any required tokens and variables. It will also ask for the Java path to use when running your project.

### EULA
Finally, you'll be given the option to automatically agree to the Minecraft EULA.

## Running the project
After installation, you can launch your project by changing the enji argument from `install` to `run`: `java -jar enji-1.0.jar run`.\
It is recommended to run the project directly through enji.

If updates are available and auto-update is enabled, enji will automatically update everything when you run the project. 