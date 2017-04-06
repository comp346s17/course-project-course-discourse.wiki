**Team Members:** Ned and Matt  
**Team Name:** Cat  
**Site Title:** Course Discourse

**Description**
	This site will serve as a way to contact fellow students who have taken classes you are interested in and listen to their feedback about the classes. The site will primarily act as a messaging service that will recommend students who took the classes you are looking for based on how similar your interests are.  
    Each user will have a profile that will contain a real name, the classes the user has taken previously, and the user’s intended or declared major(s). When a user first opens the site, they will make their profile which will be shared publicly among all users and register their account. They will then be able to search through the upcoming classes for the next semester and choose classes they are interested in. After they have selected classes, the site will suggest other students to message who have taken at least one of the selected classes. The suggestions will be made based on similarity of Major(s) and if the user’s have taken classes together before.  
    If we have more time for the project, we will work on better matching users to other users who will have similar interests outside of school. We will do this by adding in more elements to the profile such as a personality quiz and a list of interests outside of school. We would also like to add the ability to see if another user is online and potentially base suggestions off of that fact.  
    If we have additional time, we will work on integrating our site with Facebook by having the user’s profile be connected to their Facebook profile. We would then analyze the Facebook data to better identify the personalities of the users and match more similar users together so that their opinions of the class will be similar.

**Project Requirements**
	Our project requires three major components: profile creation, matching, and messaging. Profile creation will require the ability to select the classes one has been in. As there are a lot of classes offered and they are offered different years and with different sections. This will require some way to query the server with search terms to find the desired class. We will also need an efficient way to pull all of the classes offered at Macalester. The matching will require some way to run an extensive amount of code on the server as the matching process may take a significant amount of time. This part could probably be put off until the end. The messaging will require some way to actively push messages to the connected users, possibly with Websockets or AJAX. 

**Team Roles and Responsibilities**
    All team members will work on all parts of the project and will have input on all aspects of design and implementation. Inside of that, both of us will be responsible for specific sections of the site. Ned will be responsible for the matching process and Matt will be responsible for profile creation and messaging. 

**Development Plan**

4/6 - Have completed mockups for the project and decided what design to go with.  
4/13 - Have completed base HTML and JS for interaction with the site. Pages should be mostly usable but just have no data.  
4/20 - Have completed all client side HTML, CSS, JS and made it look nice. There should be Ajax calls that currently do not work that will work once the server is implemented. All interactive parts of the site should be completed, but just won’t work fully yet.   
4/27 - Have completed server backend, including matching algorithms and creating a database to hold user, class, and messaging information. Project should be completed at this point.  
5/4 - All polish and bug fixes should have happened by now.  


**Requested Support**

    Getting the class list from the Macalester site could prove tricky, especially if we want to get the class descriptions as well since they’re stored on a different page from the course numbers and course titles. We would like help on how to approach that problem or getting us access to the Macalester database.   
    We’ve never implemented websockets with Django and would like help figuring out how to do that. 
If we make it far enough to our Facebook stretch goal, we were wondering how we would go about tackling that problem. Specifically, how we would integrate with Facebook and then how we would look through all of that data and get something from it.

