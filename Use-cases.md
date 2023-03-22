GIVEN I have admin rights AND I have a need to raise a new voting**
WHEN I send POST request to BE**
THEN I expect new voting to be created in DB**
***
GIVEN I'm not admin 
WHEN I send request for creating a new voting 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm admin 
WHEN I send request for creating a new voting 
AND there is another active voting not finished yet 
THEN the request will be rejected with message "not allowed"
***
GIVEN I'm not admin 
WHEN I send request for creating a new voting 
AND there is another active voting not finished yet 
THEN the request will be rejected with message "not allowed"
***
GIVEN I have admin rights AND I have a need to start a voting
WHEN I send PATCH request to BE
THEN I expect new voting to be activated
***
GIVEN I'm not admin 
WHEN I send request for activating the voting 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm admin 
WHEN I send request for activating the voting 
AND there this one is already active 
THEN the request will be rejected with message "not allowed"
***
GIVEN I'm admin 
WHEN I send request for activating the voting 
AND there is another active voting not finished yet 
THEN the request will be rejected with message "not allowed"
***
GIVEN I am app user AND I have a need to read a voting
WHEN I send GET request to BE
THEN I expect voting to be received
***
GIVEN I'm a app user 
WHEN I send request for getting the voting details 
AND there this one no voting by provided id 
THEN the request will be rejected with message "not found"
***
GIVEN I an app user AND I have a need to read a list votings
WHEN I send GET request to BE
THEN I expect list of votings to be received
***
GIVEN I'm a app user 
WHEN I send request for getting the voting details 
AND there this no voting 
THEN the request will be rejected with message "not found"
***
GIVEN I have LNU student's rights AND I have a need to vote for the candidate
WHEN I send PUT request to BE
THEN I expect my vote to be taken into account
***
GIVEN I've no deal to LNU 
WHEN I send request for putting the vote for the candidate 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm a LNU's personnel but not the student 
WHEN I send request for putting the vote for the candidate 
THEN the request will be rejected with message "not allowed"
***
GIVEN I'm a student of LNU 
WHEN I send request for putting the vote for the candidate 
AND voting is not active 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm a student of LNU 
WHEN I send request for putting the vote for the candidate 
AND candidate couldn't be found 
THEN the request will be rejected with message "not allowed"
***
GIVEN I'm a student of LNU 
WHEN I send request for putting the vote for the candidate 
AND voting couldn't be found 
THEN the request will be rejected with message "not allowed"
***
GIVEN I have admin rights AND I have a need to delete the voting
WHEN I send DELETE request to BE
THEN I expect voting to be deleted
***
GIVEN I'm not admin 
WHEN I send request for deleting the voting 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm admin 
WHEN I send request for deleting the voting 
AND there this one couldn't be found 
THEN the request will be rejected with message "not allowed"
***
GIVEN I'm admin 
WHEN I send request for deleting the voting 
AND there this one is active 
THEN the request will be rejected with message "not allowed"
***
GIVEN I have admin rights AND I have a need to stop the voting
WHEN I send PATCH request to BE
THEN I expect new voting to be activated
***
GIVEN I'm not admin 
WHEN I send request for activating the voting 
THEN the request will be rejected with message "not authorized"
***
GIVEN I'm admin 
WHEN I send request for deactivating the voting 
AND there this one is already active 
THEN the request will be rejected with message "not allowed"
***
GIVEN I am an app user AND I have a need to view a list of available voting
WHEN I navigate to the votings list page I send a Get request to BE
THEN I expect the votings list to be received and shown on the UI
***
GIVEN I'm an app user 
WHEN I navigate to the votings list page 
AND there are no votings retrieved from the BE 
THEN "No votings available" message should be shown
***
GIVEN I am an app admin AND I have a need to create new voting
WHEN I navigate to the create votings view I send a Post request to BE
THEN I expect to be redirected to the votings list view and be able to view created voting
***
GIVEN I'm an app user 
WHEN I try to navigate to the create votings view 
AND I do not have the rights to create new voting 
THEN view should not be shown
***
GIVEN I am an app user AND I have a need to activate/deactivate a voting
WHEN I navigate to the votings list page and have the required rights I send a request to BE
THEN I expect the voting to be active/deactivated.
***
GIVEN I'm an app user 
WHEN I navigate to the votings list page 
AND there are no active votings retrieved from the BE 
THEN "No votings available message should be shown as"
***
GIVEN I am an app user AND I have a need to view a candidate view
WHEN I navigate to the candidate view I send a request to BE
THEN I expect the candidate view to be shown on the UI
***
GIVEN I'm an app user 
WHEN I navigate to the candidate view I am expected to view 
THEN information from the candidate
***
GIVEN I am an app user AND I have a need to view a candidates list view
WHEN I navigate to the candidates list view I send a request to BE
THEN I expect the candidates list view to be shown on the UI
***
GIVEN I'm an app user 
WHEN I navigate to the candidates list view I am expected to view 
THEN information for all candidates
***
GIVEN I am an app admin AND I have a need to view the information about all the voting in the system
WHEN I navigate to the admin dashboard view I send a request to BE
THEN I expect the votings information should be shown on the UI
***
GIVEN I'm an app user 
WHEN I navigate to the admin dashboard view 
THEN I am expected to view the information about all the votings