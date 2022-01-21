# The interactive 3D Model of Timisoara's points of interest

The project has been envisioned during a religion class, where, the teacher proposed an outstanding idea:
**to have a digital, 3D, highly interactive map with the points of interest of our very own town**

At first we took it as a challenge to enrich our tech stacks and to see how far can we really go. But as we dove deeper into every technology, we thought it may be helpful to layout a map of our thinking process, difficulties, adjustments, and overall the development proocess.

As such I want to briefly touch on just a few of our goals and some details about each one: 
* First of all, and the most important, the 3D map. This has proved to be one of the easier tasks as the Geographic Information System turned out to be much larger than we thought at first. Backed by a couple of very well documented APIs and resources, I am confident that the UI and UX of the map are pretty solid. Improvements can be achieved, but there are a few other features that we desire in the app that are yet to be implemented. Thus my efforts will be directed towards these functionalities, from which I may point out: 
   * Users can add points of interest to the map and modify existing ones. (For this feature further understanding the API is very likely to help)
   * Fully responsive app with CSS variables
   * Improvements over the performance. (Considering the rather hefty 3D Data Visualisation Library currently in use)
   * Testing features before merging them, probably jest or any testing library I can get working easiest.
* Secondly, the "backend". As haven't really touched on this field very much, I cannot yet describe exactly what our goals with this one are. Broadly speaking it will keep track of users, information on the various monuments and sights using the latest technologies we could get our hands on and thought would be necessary. This includes: 
    * Prisma ORM, which is a very helpful ORM for interacting with a postgreSQL database, as well as managing migrations and safely typed code, was our choice in term of "DATABASE" technology. Though not perfect, I think it can do the job.
    * NextJS will serve both the frontend and the backend. The `api` endpoint will connect the data from frontend and backend. The middleware functionality seems very useful, although I cannot say I know a lot about it.

Very soon I will comeback to write more about the backend features we set out for and how we can achieve them
Fields may change as the project is revised and (hopefully) improved upon. Nonetheless I will document the whole process as much as I can.