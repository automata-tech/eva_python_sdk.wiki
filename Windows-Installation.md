# Important

Our Python SDK has been designed to work with Windows 10. It may be possible to use the SDK with other versions of Windows, but it isn't officially supported.

The SDK also only supports Python 3.0 and higher. It won't be possible to use it with Python 2.7.

# Tool Setup

You will need a few key pieces of software to be installed before using the SDK:

-   Python 3
-   Git
-   pipenv

## Installing Python

Visit [www.python.org/downloads](https://www.python.org/downloads/) and download the latest version of Python 3 for Windows.

 

![](https://storage.googleapis.com/slite-api-files-production/files/db605ecd-d254-4b3c-8923-c94ef5f1ef7b/image.png)

Run the installer. It is **extremely important** that you tick **Add Python to PATH** at this stage. Once it is selected, click **Install Now**. 

 

![](https://storage.googleapis.com/slite-api-files-production/files/af34da9e-dd58-41a5-9c6a-9fedaf141148/image.png)

The software will take 5-10 minutes to install. Once it is complete, click **Close**.

 

![](https://storage.googleapis.com/slite-api-files-production/files/f4962479-df88-49d4-8715-dd70e01e8eaf/image.png)

 

## Installing Git

Visit [git-scm.com/downloads](https://git-scm.com/downloads) and download the latest version of Git for Windows.

 

![](https://storage.googleapis.com/slite-api-files-production/files/f2be05e9-80c7-4337-b7ec-e8818c88c8ac/image.png)

Run the installer. You will see several configuration screens, which you can leave on the default options.

 

![](https://storage.googleapis.com/slite-api-files-production/files/39d2b1f6-fb1c-413c-b6ee-3b4fe9e65a48/image.png)

## Check Install

We'll quickly check that everything has installed correctly. From the Start Menu, select **Windows PowerShell**.

Type the following then press **enter**: 

    python --version

You should see a response with the version of python you have installed:

 

![](https://storage.googleapis.com/slite-api-files-production/files/67a8f350-8b5a-4f3c-b5fa-3134dfbf0817/image.png)

Now test that Git has installed. Type the following then press **enter**:

    git --version

You should see a response with the version of git you have installed:

 

![](https://storage.googleapis.com/slite-api-files-production/files/f49c125e-7462-4e2e-b53c-77d00e12f198/image.png)

## Install Pipenv

The final tool we'll need is pipenv. From the PowerShell, type the following then press **enter**:

    pip install pipenv

It will take a couple of minutes to install. You may receive a warning that there is a new version of pip, but don't worry about this. 

 

![](https://storage.googleapis.com/slite-api-files-production/files/c264acc5-8370-4a9b-b480-f06bacc0ada9/image.png)

# Install the SDK 

From your File Explorer, create a new folder for your project. 

![](https://storage.googleapis.com/slite-api-files-production/files/77f2b7e3-e100-43eb-83c1-201210f3ce61/image.png)

Navigate to this folder from PowerShell using the **cd** command:

 

![](https://storage.googleapis.com/slite-api-files-production/files/14011592-18a0-42a2-8f66-b05c5e039c49/image.png)

Once this is done, type the following then press **enter**:

    pipenv install git+https://github.com/automata-tech/eva_python_sdk.git@master#egg=automata
