Your group will be required to deliver a 7 minute presentation in class communicating:
- documentation and images of your transportation technology investigation
- motivation (and/or need) for your design (why should we care?)
- a brief demo in class of your working prototype
- a brief video (1-2 min) of your prototype in situ

You will need to submit the following materials online through a post (only one per group) on the course blog:
- a title for your project
- one paragraph of text describing your project (250 words max)
- your observational documentation
- design process documentation (intermediate designs, sketches, ideas)
- a brief video (1-2 min) of your prototype in situ
- an instructable-style process document describing the step by step making of the work
----------------------------------------------------------------------------------------------------------------
>>> Title: Loca-shoes

>>> Paragraph of text describing the project: 
We designed and created a device that can monitor your location and display through lights and vibrators on your shoes how close you are to your target, and/or how much time you have left to reach your target. This can be used more practically as a tool for running and exercising, or it can be used as a game. The user can insert in the GPS a location of say, “hidden treasure,” and the user will have to search for the treasure using their shoes as indicators. As they get closer to their target the shoes will vibrator and change colors. For exercise purposes, the user can simply make the treasure location the location of their end goal. Our device is able to monitor the time it takes for the user to reach their end goal and gives the user feedback when they are running out of time. This is practical for runners to know when they need to pick up the pace, and it also raises the stakes for games such as finding “hidden treasure.”

>>> Observational documentation:
TBD

>>> Process documentation/Step-by-step making:
1. Sketch out the design of your GPS shoes. How do you want the user to receive feedback? We decided to use neopixels and a vibrator to notify the user of useful information.
2. A 5-by-5 neopixel board proved to be the best idea for user feedback because we could display directional arrows, and even the time it took to get to the location to the user.
3. The best location for the vibrator is on the tongue of the shoe because it is more out of the way than any other location but it will still effectively notify the user.
4. The wires from the neopixels and vibrator will go up the leg of the user to a fanny pack that holds the Arduino and GPS shield.
5. Once the GPS shield came in the mail, we soldered it together.
6. In the meantime, we worked on the code for the neopixels. We needed to display arrows in 8 different directions, as well as an ‘X,’ indicating that there is no GPS signal. Additionally, we need to have the neopixels display the time it took the user to reach their target. A time feature is included in the GPS so we just need to tap into that.
7. Once our neopixels arrived, we soldered them together into a 5x5 grid. Once they are all put together, we will be able to test our bitmaps for the neopixels.
8. Bitmaps proved successful after testing and making a few changes. Now we start working on the GPS programming.
9. The first step in programming the GPS was to have the longitude and latitude coordinates update as the user moved.
10. 
Other ideas we had in development: Using the accelerometer function, making a sort of dance game, using a shoe-click feature, etc...

>>> Video: 
TBD

>>> Motivation: why should we care?
Loca-shoes will help runners select a specific location that they want to arrive at; that way, even if they do not know the route to get there they will be able to successfully get there with loca-shoes’ guidance. Loca-shoes also notifies runners when they’re getting close to their target without them having to pull out their phone. After the run, Loca-shoes tells the runner how long it took for them to get to their target and their average speed. Loca-shoes has functionality beyond just exercise, though. It can be used as a game or as a simple directional/walking tool. As a game, Loca-shoes can set a target of say, “buried treasure,” and as the user gets closer to the target the neopixels on their shoes will change colors – much like a hot/cold game. For casual walkers, Loca-shoes will light up orange at night for safety purposes, and also can direct the user to their location if they don’t know the path they should follow.
