## Installation
This section will mostly be a repeat of the first few sections of Ai03’s guide.

We’ll be using [KiCad 6.0.1](https://www.kicad.org/download/) (the latest stable version as of writing). The installer file is about 1 GB (make sure you aren’t installing a lite version), and KiCad itself takes about 6 GB of storage.

Make sure these options are enabled when installing:

![image](https://user-images.githubusercontent.com/23428162/151098265-421e1b77-7c49-43e6-9063-ec033a1e1ddb.png)


Also download [GitHub Desktop](https://desktop.github.com/). We’ll be using it to set up a git repository which is useful for tracking version history.

> NOTE: If you want to learn more about Git/GitHub, I recommend the following video: [Git Tutorial for Beginners - Git & GitHub Fundamentals In Depth](https://www.youtube.com/watch?v=DVRQoVRzMIY). Git is a powerful tool for software related projects, so learning to use it correctly is definitely something I would advise if you tackle these sorts of projects often.

## GitHub Desktop
> If you’re familiar with Git/GitHub, feel free to set up a repo however you’d like.

Once GitHub Desktop opens, create a new repository (File > New repository…):

![image](https://user-images.githubusercontent.com/23428162/151100217-d1e8e0ce-a621-4540-985e-f5364e92e2f7.png)


Give your repository a name and description (I recommend a name in lowercase separated by dashes). 
For the path, you can choose whatever you like. 
It will create a folder in the path that you choose with your repository name (in this case `C:/Users/.../Keyboards/pcb-guide`).

![image](https://user-images.githubusercontent.com/23428162/151098341-e947e954-9765-445b-81b9-949d6988dc0d.png)


Once it is set up, publish the repository as below:

![image](https://user-images.githubusercontent.com/23428162/151098364-c009f2fa-b549-41c5-98f5-4c534bb22bc7.png)


If you want, you can untick `Keep this code private`:

![image](https://user-images.githubusercontent.com/23428162/151098373-18e15f2d-26b2-4565-91b6-2cc1e631df67.png)


If you go to where you created your git repo, you should see the following files:

![image](https://user-images.githubusercontent.com/23428162/151098389-391f1d07-3e92-42f3-82e2-f70dfc9840e9.png)


Note: if you can’t see the `.git` folder or the extension names (e.g. `.md`), you should check the following boxes in File Explorer:

![image](https://user-images.githubusercontent.com/23428162/151098410-f128d708-ff7c-44e0-b139-5990641a5e5a.png)


If you go to your repo on the GitHub website, it should look something like this:

![image](https://user-images.githubusercontent.com/23428162/151098419-4bdfcc49-d167-4338-b20e-f7b056e356f6.png)


Feel free to adjust it how you would like, by modifying the `README.md` or otherwise. For the purposes of this guide, I won’t be bothering.

## KiCad
Now open KiCad. It should look like this:

![image](https://user-images.githubusercontent.com/23428162/151098659-a7f20028-81ca-45cd-a6b0-5bcac1e64450.png)


Create a new project (File > New Project...):

![image](https://user-images.githubusercontent.com/23428162/151098467-94830dff-6e14-4c62-a1e2-b450335b8bef.png)


Save the project file in the repository folder created earlier. Make sure to uncheck `Create a new folder for the project`. Name the project whatever you want, but generally it’s easiest to just name it the same thing as the repository:

![image](https://user-images.githubusercontent.com/23428162/151098548-f895c37a-ed24-4632-988f-e7a182007862.png)


Just press `Yes` if you see this pop-up:

![image](https://user-images.githubusercontent.com/23428162/151098490-3b197670-2f50-49ea-b59c-bf1f6f8deea8.png)


## Installing KiCad libraries
A KiCad library generally contains symbols, footprints and/or 3d models for use in KiCad. KiCad comes with many common symbols and footprints in the libraries installed by default, however footprints/symbols for things such as MX switches require a third-party library.

I recommend [marbastlib](https://github.com/ebastler/marbastlib). It has a large range of footprints for all types of keyboards, however, note that some of the footprints are untested (they haven’t been put on a production board for physical testing, but should theoretically be correct). We’ll only be using confirmed working footprints in this guide.

Now let’s install the marbastlib library as a git submodule. Open the git bash as shown: 

![image](https://user-images.githubusercontent.com/23428162/151098886-13ecbfbf-15e2-4277-b8ae-c99e8f9a3301.png)


This should open a bash terminal:

![image](https://user-images.githubusercontent.com/23428162/151098902-ef15afd9-9b79-466b-902c-e5de947587af.png)


From here, just type `git submodule add https://github.com/ebastler/marbastlib`. Then open the `.gitmodules` file as following:
```
[submodule "marbastlib"]
    path = marbastlib
    url = https://github.com/ebastler/marbastlib
    branch = untested
```
Then run `git submodule update --init --remote`.

This will install the marbastlib with the included untested footprints (in case you need them).

> NOTE: If you need to remove a submodule, see [this link](https://stackoverflow.com/questions/1260748/how-do-i-remove-a-submodule/1260982#1260982). 