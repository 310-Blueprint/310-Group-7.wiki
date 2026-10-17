# What was refactored

Upon inspection of the code left behind. We realised that the application fetching code was hardcoded to always return it grouped by the status column. This worked for the previous group's implementation as they only needed to fetch applications to display on the dashboard, which would need it grouped by status. However, as we wanted to implement more features that could potentially need to retrieve a list of applications we realised that this was a technical debt.

Therefore, the application fetching code was refactored to be broken down into multiple parts. A `fetchApplication` function that could fetch all applications and return it as a flat list, and then another function used to sort or group the applications as desired (to ensure functionality of legacy code). 

Another things we noticed during this refactor was that some information of the application like status and position was not given in the application object, so this was also changed to include such information as it could be useful for newer features.

# What this improved