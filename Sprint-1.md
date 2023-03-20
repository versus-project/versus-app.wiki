# Sprint 1

### Hamza Remmal (Scrum Master)

In this sprint, I've refactored the code related to the authentication with mail. I've also added the possibility to connect with a Google Account. In this sprint, as the first one, I've spent many hours learning the tools to use. I've also handled all the meetings and all the merging process. As of the estimation, I was way off due to the fact that we've had to learn our way to do things.

### Adam Mernissi Arifi 

At first ,I had to learn how to work with the API of Google Maps.I implemented the map , the option to choose a radius , wihch will be useful later to filter the sport campuses by closeness, and also the request location permission, so that we can get the location of the device.Unfortunately some methods like request location permission,choosing the "places" (which are the sport campuses) and the adding of markers cannot be tested or (there's no point to). I pushed a last commit where I deleted the methods that will be used until later , I  didn't merge it because we realized it didn't affect the global test coverage much and provide some useful functionalities.

### Aymane Lamyaghri

For this sprint, I had to first learn Figma in order to implement the design of the schedule interface, after designing it, I had to export it to  android studio  and add the functionalities  of the buttons and display the appropriate texts  when needed, I finally populated the  schedule with some random data, that will be deleted in the next sprint when we link the schedule to the database. This sprint was quite hard, because I had to learn new Tools such as Figma.Finally, my time estimate was a bit wrong (12h estimate, ~15h actual).

### Mehdi Ziazi 

For this sprint, I had to set up the foundation of the offline mode, from detecting the moment we switch offline to the caching using the Room database and providing an interface to use it. More specifically, it started with designing an interface for the database manager, the object that will perform the insertion and fetching of data asynchronously. Then I implemented a network manager that allows us to check if the device has any kind of connection. I also implemented the cached post that is how the posts will be stored in database and the queries the Post database supports. Then what remained was build the room database and the object that issues queries to have the interface ready.
My estimation was wrong as I estimated 15h and spent a little more than 20h on it.

### Abdessalam Derouich

This sprint, I added the necessary api (All the classes and methods) that are used 
to create posts, insert them in the firestore database, fetch and delete them 
The main sprint remarks were :
- Not seriously taking into account merging and testing 
when doing task estimation which take a pretty long time.
- poor task split on my part that allowed some tasks to take 
way more time than others instead of splitting them further.

### Alexander Mueller

This sprint, I learned how to use figma to design screens for the app, and how to use the recycler view.
Overall, I need to learn more about android layouts, as getting the layouts to look correct was not easy. I also need to learn more about testing, as I am not sure how to test fragments and layouts in isolated environments. I spent a good amount of time testing an espresso fragment tester that I could not get to work, so it was hard to test my work since it was just displaying data. 
### Overall 

As the first sprint, we've had to learn quite a lot of material. This impacted our estimation for the tasks. 
Most of the back-end is now done, we still have to link everything together :-).
We are happy of the result we've accomplished and we are looking forward to the next sprint.

Cheers,

The Dev Team.
