You may notice we added in Custom Judgment UI (totally not stolen)

in here I, Cat - Matt will show you how to add your very own Custom UI

# Making The Sprites

Inside assets/shared/images/judgements you will see a template folder

![image](https://user-images.githubusercontent.com/88756260/163658811-411aa9a8-4953-41c9-ab97-92d8ffd08c61.png)


This Folder Contains The Default Judgments with both Normal And Pixel

Yes its required to have both Normal and Pixel assets or it will not work

make a copy of the folder and rename it to whatever you want

here is a example

![image](https://user-images.githubusercontent.com/88756260/163658844-9d3d3319-760d-4aab-80bd-a271f829f893.png)

open the folder that you just created and edit the spites to liking

another example

![image](https://user-images.githubusercontent.com/88756260/163659082-2d609705-f1e8-4be8-94ca-482b1bb9133f.png)

# Coding in the sprites

inside of PlayState.hx search up ```switch (ClientPrefs.uiSkin)```

should see this

![image](https://user-images.githubusercontent.com/88756260/163659163-e22fb06c-8984-4d45-8e7c-a05f5f5dcf2b.png)

and do somthing like this

![image](https://user-images.githubusercontent.com/88756260/163659211-c1f30fb3-4825-4c89-9f66-4ca0d712d6c2.png)

then save

now go inside of ```options/VisualsUISubState.hx```

and find this line

![image](https://user-images.githubusercontent.com/88756260/163659274-febe7c78-7120-420f-99ef-758a14b0714c.png)

add the same title as you named it inside of playstate

![image](https://user-images.githubusercontent.com/88756260/163659292-c0c946be-d1e5-47c8-9026-2bb003cbcf8b.png)

Then Compile

As you see our custom judgement is here

![image](https://user-images.githubusercontent.com/88756260/163659388-3938fc90-b00d-4ec1-b3f2-873cd855f1be.png)

even more examples

![ezgif-5-01f70b368f](https://user-images.githubusercontent.com/88756260/163659535-3ccfa729-9385-422d-b0d0-a65238c0849e.gif)

