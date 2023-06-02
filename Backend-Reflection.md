# Welcome to the API-Project wiki!

### Is there any code that works, but could use improvement?
* I utilized a number of different nested for loops, but wasn't able to refactor as a result of prioritizing functionality for the project deadline. For example, 

<img width="350" alt="Screen Shot 2023-05-22 at 12 29 00 PM" src="https://github.com/melodyyoo/API-Project/assets/123515203/1045d3d7-b5d2-4c9d-87d6-a3b68a86dd09">

rather than doing another forEach within the for loop to add the `avgRating` property to each spot, I could have used Sequelize's aggregate COUNT function and divided by reviews.length.

### What was implemented to make the code DRYer?
* In order to make the 'Get all Spots' route handler more DRY (Don't Repeat Yourself), I created a separate file to export pagination and query filter functions from. A function called `validateQuery` was invoked (as so: `const options = validateQuery(req.query)`) to create the appropriate error messages for invalid req.query properties. Subsequently, the `buildingOptions` function in the validation.js file serves to create a where object to include in the query to find all spots(as so:`const spots = await Spot.findAll(options)`. This function filtered specific spots based on latitude, longitude, and price. Having these two functions imported from a separate file made the code for getting all spots much more manageable and readable.

### What were the biggest challenges?
* Familiarizing myself with Render, PostgreSQL, and Git
* * Learning about the relationships between the dev, main, and feature branches was a challenge because I was fearful that any mistake with push or pull requests would result in an irreversible change. This was the case for Render and PostgreSQL as well. I spent a good chunk of time researching how the three work together and asking questions to my project advisor for clarification.

* Eager loading over lazy loading
* * There were instances where I made multiple queries which could have been accomplished in less queries or one by eager loading. Though the route handlers were functioning as they were intended to, if the number of users expanded and the data became less scalable, the user experience would be negatively affected as a result of the lazy loading. For the next project, I think it will be critical to have a good database schema to efficiently eager load. 

### Any advice you could give to another developer looking to do the same thing as you?
* I found the Kanban boards to be a great way to track my progress throughout the project. I was able to reach every daily goal I set for myself as a result of the cards, and felt motivated every time I completed a task and moved it from 'In Progress' to 'In Review'. The API docs were very lengthy to scroll through so the cards also helped to skim through all the tasks yet to be completed.

* MDN and the Sequelize docs were vital resources for this project. I also referenced previous App Academy readings and practices various times as a refresher for concepts that were covered in previous weeks. Having limited help from TA's on the project gave me insight into what the actual industry will be like.
 




