For this week, we have worked on several features of our mobile application to improve to the application<->user interactions. 

1. We have implemented several asynchronous methods that prevent the GUI from freezing when large computations are taking place (e.g a GetDataFromFirebase async method that pulls album data,among other things, from firebase and loads them into the correct corresponding class of the main activity). The next step is to try and separate all non-user background operations into separate threads from the main thread. 

2. We have created a listview for the albums of an artist that scales with how many albums the artist actually has. 

3. Fixed several bugs involving user authentication and the search artist function.

TODO:
- Implement more fragments instead of using all the activities we are using. This will simplify the code and make it easier to change between views. Perhaps this will entail making only one main activity and using fragments for all other views.

- Better separate our code into user/backend classes and modules. 
    