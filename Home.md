# Pocket Parking
**What is Pocket Parking?**  
Pocket Parking is a software for automated parking, finding an empty spot inside a parking lot and parking in it. A mod for the [SMCE_gd](https://github.com/ItJustWorksTM/smce-gd/) emulator that creates a parking lot is included for testing.

**Why is Pocket Parking necessary?**  
> "20 percent of car accidents happen in parking lots" - [MotorBiscuit](https://www.motorbiscuit.com/an-alarming-number-of-car-accidents-happen-in-parking-lots/)  

Pocket Parking aims to lower driver accidents within parking lots by taking an automated approach to the problem. Driverless parking is not only safer, it is also quite efficient and time saving.


**How will Pocket Parking work?**  
Pocket Parking will use the car's sensors to detect obstacles and avoid collisions, detect occupied/free parking spots, and detect paths in search of a parking space. The system will detect presence of pedestrians make decisions of how to keep distance to avoid harm to them.

## Major Milestones
[Internal Map of Parking Lot](https://github.com/DIT113-V22/group-02/wiki/Internal-map-of-parking-lot)
[Basic Car Control](https://github.com/DIT113-V22/group-02/wiki/1.-Basic-Car-Control)  
[Parking lot terrain](https://github.com/DIT113-V22/group-02/wiki/2.-Advanced-Car-Control)  
[Android Application](https://github.com/DIT113-V22/group-02/wiki/3.-Android-Application)  
[Advanced Parking Algorithms](https://github.com/DIT113-V22/group-02/wiki/4.-Advanced-Parking-Algorithms)  
[Internal Map of Parking Lot](https://github.com/DIT113-V22/group-02/wiki/Internal-map-of-parking-lot)

## Github issue workflow
Some rules regarding on how to use work on issues.

1. go to the issues page, click on "Create a new branch for this issue or link a pull request." which creates a branch meant for just that issue

2. go to the Scrum Board and move the issue you are working on to "in progress" (if the issue does not exist on the scrum board, go to the issue on the issues page and add it in the "Projects" tab)

3. every commit made to the new branch should mention the issues ID (#XX) and follow The seven rules of a great Git commit message

4. after an issue has been solved, merge the new branch with master. The pull request should: 
* have the issue ID in the title
* assign yourself and others who have been working in the branch in the "assignee" tab
* close the issue by selecting the issue in the "Development" tab or write "This closes issue #XX"
* should reference the current sprint in the "Labels" tab
* If the issue has the "bug" label, add that label to the Pull request as well
* should make sure the pull request is connected to the correct milestone in the "Milestone" tab
* should add at least one person from the team as a reviewer to the "Reviewers" tab
* move the issue on the Scrum Board to "To be verified"

5. if the pull request gets accepted, the reviewer should merge the branch and move the issue on the scrum board to "Done"

## The seven rules of a great Git commit message

Separate subject from body with a blank line https://cbea.ms/git-commit/#separate

Limit the subject line to 50 characters https://cbea.ms/git-commit/#limit-50

Capitalize the subject line https://cbea.ms/git-commit/#capitalize

Do not end the subject line with a period https://cbea.ms/git-commit/#end

Use the imperative mood in the subject line https://cbea.ms/git-commit/#imperative

Wrap the body at 72 characters https://cbea.ms/git-commit/#wrap-72

Use the body to explain what and why vs. how https://cbea.ms/git-commit/#why-not-how 

# Modding

In DIT113-V22/group-02/mod directory, for the mod to be recognized by the emulator, one needs to find a file called "ppmod.pck" and copy-paste it in a folder called "mods" in the user directory of the SMCE-Godot app:

For Windows: C:/Users/admin/AppData/Roaming/Godot/app_userdata/SMCE

For Mac: ~/Library/Application Support/Godot/app_userdata/SMCE/mods

For Linux: ~/.local/share/godot/app_userdata/SMCE/mods/

It is also important to run the sketch in DIT113-V22/group-02/arduino/smartcar directory, as it also contains the necessary config files for the mod to work correctly on the emulator.
