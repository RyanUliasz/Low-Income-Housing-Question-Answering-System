## Overview

This project addresses the problem of little available knowledge on low-income housing in Gainesville. It will help those that run into the often problems of confusing government websites and complex application rules. This project will intend to make the search process regarding low-income housing much easier by creating a question answering system that provides individuals with answers to their low-income housing questions. The goal of this project is to reduce the difficulty and time of the search process for users that are looking for information on low-income housing. To validate my approach, I collected the data from the U.S. Department of Housing and Urban Development (HUD) and the Florida Housing Finance Corporation, which includes information on financial eligibility requirements and maximum affordable rent costs. I selected the DistilBERT-based QA architecture model due to its ability to provide users with information in a fast and efficient way, while also keeping things simple and straightforward for the user.


### Author

Ryan Uliasz

### Example Input and Output 
| Input                      | Output                    |
|----------------------------|---------------------------|
|"What is the 60% AMI income cap for a 4-person family?" | $62,400   |
|"The rent limit for a 2-bedroom unit at 50% AMI?" | $1,170   |
|"What is the 2026 FMR for a 3-bedroom apartment?" | $1,868   |
|"Can you tell me the median family income for the county?" | $106,700   |
|"I need the 80 percent AMI income for a family of 5." | $89,856   |
|"What is the maximum rent at 120% AMI for a studio?" | $2,184   |
