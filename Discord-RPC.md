# How to Make a Custom RPC for your Mods

## Since this engine will probably continue to use Psych's RPC code, might as well show you how it works, it's pretty simple really.

### 1. Go to the [Discord Developer Portal](https://discord.com/developers/applications). From there, you should see this:

![image](https://user-images.githubusercontent.com/87618246/162974909-8d844df3-6440-49a3-9694-06e5689591b5.png)

### 2. Once on this page, click "New Application" on the top right corner of the screen. Doing so will give you this pop-up:

![image](https://user-images.githubusercontent.com/87618246/162975429-dd2f1034-c3b5-43c5-a356-22ce31a79657.png)

### 3. Name your App whatever you want, once created, you should see this:

![image](https://user-images.githubusercontent.com/87618246/162976259-f80cedfb-ea55-47f7-ab25-61f353476f1a.png)

### 4. This is the last thing you gotta do in this site, go to "Rich Presence", then down to "Art Assets", shown below:

![image](https://user-images.githubusercontent.com/87618246/162976676-ff7d089f-3b57-48d8-ba91-101925ed13a0.png)

### 5. From there, you can add your logo and icons there, but make sure your logo is labeled as "icon" and icons are named after the name of the icons in the game files, but without the "icon-" suffix, for example:

![image](https://user-images.githubusercontent.com/87618246/162977157-6a3393b2-282d-4e68-9748-2112bc787c6f.png)

## 6. Now go to Discord.hx in the source code, and paste your app ID where the current ID is at, and you're done, the engine will handle the rest:

![image](https://user-images.githubusercontent.com/87618246/162977688-348bd3a3-9450-4f1a-811d-dcb219784bc1.png)

# If Done Correctly, you should have a custom Rich Presence for your mod, as shown below:

![image](https://user-images.githubusercontent.com/87618246/162978228-122ff64f-b013-4163-8931-bd3a6ffd10c5.png)





