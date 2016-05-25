Welcome to the SQ_Project wiki!

Group Members: Clifton Clunie, Diogo Bernardo and Ruben Maia.

In this space we are going to show the **User Stories** and **Acceptance Test** that have been developed on the Jenkins Pipeline. 

1 - Title: See information about team members

As a user 
I want to visit the team site 
So that I can see the information about the team and his members, like team name, members names and photo!

	Scenario 1 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the team information 
	Then I can see a team member name.
	 
	Scenario 2 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the team information 
	Then I can see a team member description

       Scenario 3 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the team information 
	Then  I can see a team member photo

       Scenario 4 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the member name and description and the photo is not loaded
	Then  the application show an error about displaying the photo.

       Scenario 5 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the member name and photo and the description is not showed.
	Then  the application show an error about displaying the description.

       Scenario 6 - Acceptance Criteria:
	 
	Given that the site is up 
	When  I look to the member photo and description and the members name is not showed.
	Then  the application show an error about displaying the members name.




2 - Title: See individual information

As a user 
I want to click in a team member and go to his personal page 
So that I can see the specific information about the member like, name, photo, address, contacts, social media links, his CV, skills and professional experience.
	 
	Scenario 1 - Acceptance Criteria:
	
        Given that the link for a team member page is working
	When  I click on going to members personal page and the request was less than 20 seconds
        Then  the site is redirected to that member personal page.

        Scenario 2 - Acceptance Criteria:
	
        Given that the link for a team member page is working
	When  I click on going to members personal page and the request was more than 20 seconds
        Then  the site show an error message of "time out"


3 - Title: Return to team page

As a user 
I want click the top left icon, (team name) 
So that I can return to the main site page (Team Page).
	 
	Acceptance Criteria:
	 
	Given that the link in the top left is working
	When  I click it  
	Then  I will be redirected to the main page
	

4 - Title: See social network of a team member

As a user 
I want click in the social network links of a member  
So that I can visit is social network page.
	 
	Acceptance Criteria:
	 
	Given that the link in of the social network is working
	When  I click it  
	Then  a new tab will open and I will see the profile of the social network of that member.
	

5 - Title: See team projects

As a user 
I want to click in the link Projects on the menu 
So that I can see all projects of that team
	 
	Acceptance Criteria:
	 
	Given that the link is in the navigation menu
	When  I click it  
	Then  I want to be redirected to a page where all the projects of the team are exposed!
	
	
6 - Title: See projects details

As a user 
I want to click on a project in the Team Projects page
So that I can see more detailed information about those projects
	 
	Acceptance Criteria:
	 
	Given that the link in  a project is working correclty
	When  I click it 
	Then  I want to be redirected to a page where some details about that project are available
---

7 - Tittle: User leave a comment on the page
	
As an user
I want to leave a comment on the page
So I can share my opinion with other page users.

	Scenario 1 - Acceptance Test:

	The site is up
	given that the user has a valid email
	and the comment is less than 140 characters
	Then the page accept the comment 
	and display a successfully message.

	Scenario 2 - Acceptance Test:

	The site is up
	given that the user has a valid email
	and the comment is more than 140 characters
	Then the page doesn't accept the comment 
	and display an error message.

	Scenario 3 - Acceptance Test:

	The site is up
	given that the user has an invalid email
	and the comment is less than 140 characters
	Then the page doesn't accept the comment 
	and display an error message.

	Scenario 4 - Acceptance Test:

	The site is up
	given that the user has an invalid email
	and the comment is more than 140 characters
	Then the page doesn't accept the comment 
	and display an error message.

8 - Tittle: User opens a member photo
	
As an user
I want to open the photo of a member.
So I can see better the photo.

	Scenario 1 - Acceptance Test:

	The site is up
	given that the user click to open the photo
	and request was less than 10 seconds 
	Then the page display the picture

	Scenario 2 - Acceptance Test:

	The site is up
	given that the user click to open the photo
	and request was more than 10 seconds 
	Then the page don't display the picture
	and show an error message. 
