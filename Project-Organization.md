# Scrum Methodology

We decided to use scrum boards for this project. For each sprint, we created a new board. We had a weekly meeting on Wednesday during which we discussed the scrum board and updated it according to our progress. During the first meeting after the start of a new sprint, we re-evaluated the backlog and checked the assignment of the tasks. This method worked well since we were able to focus on the tasks that were due during that week. 

## Our scrum schedule and communication channels
A daily scrum was not an option. We had a What’s App channel where we discussed our progress almost daily.  We decided on regular meetings once a Week, on Wednesdays 19:00 using Teams. 
![](https://github.com/fayepsr/ase/blob/main/wiki_images/doodle.png)

## Our Sprints and our Scrum Master
Our Sprints were adapted to the project deliverables. At the beginning of each Sprint we would assign to a person of the team the role of Scrum Master. They would organize the flow of our meetings, and they would be responsible for the task assignments and Backlog in Trello. 
* February 28, 2022 → March 14, 2022 [Scrum Master: Charlotte]
* March 14, 2022 → March 28, 2022 [Scrum Master: Nina]
* March 28, 2022  → April 11, 2022 [Scrum Master: Sukriti]
* April 11, 2022 → May 2, 2022 [Scrum Master: Foteini]
* May 2, 2022  → May 16, 2022 [Scrum Master: Manu]
* May 16, 2022  → May 30, 2022 

## Sprint Planning and Sprint Review
The first Wednesday of each Sprint was our Sprint Planning. 
During the last weekend of each Sprint we had an extra meeting for our Sprint Review. 

![](https://github.com/fayepsr/ase/blob/main/wiki_images/TeamsMeetings.png)

## Trello Kanban Board 
During the Sprint Planning, we would revise our backlog and assign the different tasks in Trello.
You may find below some progressive Print Screens from our Trello Board.  

![](https://github.com/fayepsr/ase/blob/main/wiki_images/trello%201.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/trello%202.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/trello%203.png)



# Versioning
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning1.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning2.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning3.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning4.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning5.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning6.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning7.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning8.png)

For this project, we decided to use a “trunk”-based versioning approach (e.g. see https://trunkbaseddevelopment.com/) as we wanted to keep the versioning as simple as possible. The idea is that short-lived branches are created for the development of a feature (feature-branches) and then directly pulled into the main branch when a feature is completed. Like this, the branches are kept very close to the main branch which reduces merge conflicts. In the beginning, we had a little bit of trouble with this approach because there were many changes on the main branch and the feature branches got out of sync very quickly. The approach worked better starting in the middle of April because there were not as many changes anymore that concerned the same code parts. Another problem was that we sometimes forgot to mention to our team mates on which branch we were currently working which sometimes caused confusion. Also, we should have deleted the branches more often. 

# Timeline Overview
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Gantt1.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Gantt2.png)
## February 28, 2022 → March 14, 2022
This was our envisioning part. We had to study and reflect on the requirements of the project and decide on the technologies to use. We also decided on the above mentioned Scrum scheduling, the tools to use and our communication channels. An important decision made at this step was the branching model to use. 
## March 14, 2022 → March 28, 2022
### Environment Set Up - Single Container 
During this step we had to find a way to run all the needed environments. We had set up a single container that would have JAVA, python and PHP-apache installed.

### Decided on the Cloud Provider to use - Our deployment setup 
On our initial discussions we have decided to use either Heroku or AWS lightsail. We have proceeded with Amazon lightsail subscribing to the first 3 months free trial. We did our first deployment. 

### Running Examples
We had completed the sprint with some trivial examples where one could just run python and java through PHP. In our first version, we had decided to run everything in a single container, via one service. If everything went well, we would then proceed to a microservices approach. 

### Model Training
![](https://github.com/fayepsr/ase/blob/main/wiki_images/ModelTraining_forPython.png)

## March 28, 2022  → April 11, 2022 
### Containerization Revision: From a single container to a microservices architecture
We had revised our single-container architecture. We have decided on setting up 3 containers. One for the front end for React, one for PHP and one for the python and JAVA part that would handle the model. 

### Pulled data from git repository for the model training
It was difficult to find multiple repositories for some languages. For  that reason we wrote a python script that would get the html of all pages like [https://github.com/topics/kotlin?page=](https://github.com/topics/kotlin?page=3)1 , https://github.com/topics/kotlin?page=2 …. find the <a> tags with the links from the different repositories and write a script to pull them.

![](https://github.com/fayepsr/ase/blob/main/wiki_images/Pull_Kotlin_projects.png)

### First React Application
### Working Endpoints (PHP and Flask API)

## April 11, 2022 → May 2, 2022 
### Added App authorization
### Testing
### Logging
### S3 buckets for persisting new trained models 

## May 2, 2022  → May 16, 2022
### Changed Endpoint Response according to Marco’s Recommendations 
It was suggested that for a customer like github it would be better if we did not return a whole HTML document. We decided to add a “mode” parameter in our API and return either the HTML or a JSON object.
### Changed Training Logic according to Marco’s Recommendations 

### Testing - Github Actions

## May 16, 2022  → May 30, 2022
Final changes, testing, and documentation done 









# Pull-Requests
We used pull-requests as rigorously as possible for updating the main branch. Whenever someone finished a feature, they opened up a pull-request and let the other team members know in our group chat. Then one of the team members would have a look at the code and either write some comments or directly go through the code with the feature developer. If all the tests pass and no changes had to be implemented, the other team member would accept the pull request. Otherwise the team member that did not write the code would deny the pull request and the feature developer had to implement the changes first and open up a new pull request. We did not use pull-request if: 
* we had an important bug fix and a second person checked the fix
* we changed files that did not contain code (e.g. readmes)
* for the CI pipeline

# Additional Project Organization Information


### Options for Containerization 

Can be found here - https://github.com/fayepsr/ase/blob/main/wiki_images/Container%20and%20Components%20Deliverable%201.pdf

### Highlighting Gantt Chart

Can be found here - https://github.com/fayepsr/ase/blob/main/wiki_images/Highlighting%20Gantt%20Chart.xlsx


