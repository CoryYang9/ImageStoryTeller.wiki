### Part 1: GAE Issues 

We did not face any issues with the Google App Engine and Google App Engine Datastore part.


### Part 2: GAE Datastore
1. Stored Data : In this application, we have created kind UserImage which stores ImageID ,ImageStory and ImageUrl Properties. Also, in UserImage kind there is Name/Id property which is unique and auto generated.
2. Retrieve Data : To retrieve data from datastore, we run a query that pulls the specific row from the "UserImage" whose ImageID equals the one provided in the query and sends the response back to the browser. 

The query we used for retrieve data from datastore:
```
 Query query = new Query("UserImage").setFilter(new Query.FilterPredicate("ImageID", Query.FilterOperator.EQUAL, imageId));
```

3. The Kind we used in our application is UserImage.

![image of datastore dashboard](https://github.com/CoryYang9/ImageStoryTeller/blob/main/Screenshots/datastore.png)

4. Entity and properties

![entity and property](https://github.com/CoryYang9/ImageStoryTeller/blob/main/Screenshots/entity%20and%20properties.png)

5. Add or Update data : To Add or Update data, we used following code in .java file. which create new entity with provided ImageID in UserImage. If there is already data exist with the provided ImageID the code will update the entity with new data in UserImage.

```
Entity User_Images = new Entity("UserImage",imageId);
        User_Images.setProperty("ImageID",imageId );
        User_Images.setProperty("ImageUrl", imageUrl);
        User_Images.setProperty("ImageStory", imageStory);
        
        datastore.put(User_Images);
```

### Part 3: GAE app engine dashboard

![App Engine dashboard](https://github.com/CoryYang9/ImageStoryTeller/blob/main/Screenshots/appengindashboard.png)




