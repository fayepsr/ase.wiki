# Scrum Methodology

We decided to use scrum boards for this project. For each sprint, we created a new board. We had a weekly meeting on Wednesday during which we discussed the scrum board and updated it according to our progress. During the first meeting after the start of a new sprint, we re-evaluated the backlog and checked the assignment of the tasks. This method worked well since we were able to focus on the tasks that were due during that week. 
Timeline

# Versioning
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning1.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning2.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning3.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning4.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning5.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning6.png)
![](https://github.com/fayepsr/ase/blob/main/wiki_images/Versioning7.png)

For this project, we decided to use a “trunk”-based versioning approach (e.g. see https://trunkbaseddevelopment.com/) as we wanted to keep the versioning as simple as possible. The idea is that short-lived branches are created for the development of a feature (feature-branches) and then directly pulled into the main branch when a feature is completed. Like this, the branches are kept very close to the main branch which reduces merge conflicts. In the beginning, we had a little bit of trouble with this approach because there were many changes on the main branch and the feature branches got out of sync very quickly. The approach worked better starting in the middle of April because there were not as many changes anymore that concerned the same code parts. Another problem was that we sometimes forgot to mention to our team mates on which branch we were currently working which sometimes caused confusion. Also, we should have deleted the branches more often. 

# Pull-Requests
We used pull-requests as rigorously as possible for updating the main branch. Whenever someone finished a feature, they opened up a pull-request and let the other team members know in our group chat. Then one of the team members would have a look at the code and either write some comments or directly go through the code with the feature developer. If all the tests pass and no changes had to be implemented, the other team member would accept the pull request. Otherwise the team member that did not write the code would deny the pull request and the feature developer had to implement the changes first and open up a new pull request. We did not use pull-request if: 
* we had an important bug fix and a second person checked the fix
* we changed files that did not contain code (e.g. readmes)
* for the CI pipeline


