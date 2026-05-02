# Use Case => New landing price for club members
In many cases, the landing prices are not just one for all, but could have different pricing depending if you are member of the club or not.

## Pre-requisite
A membership must be defined. If it doesn't exists, create one using "Setup" => "Membership Types" => "Create New Membership Type".

## Duplicate the article
"Setup" => "Articles", and choose the article you want to overwrite then use the "Duplicate" button to create a new copy of the article. Change the description, set the "Must be member of" field to the wished membership and set the "Superseed" to the previous article:

<img width="836" height="367" alt="image" src="https://github.com/user-attachments/assets/43f20d02-5331-4b6d-8ccb-81af164cf9a1" />

## Edit the pricing
In "Finance" => "Landing Pricing", the new article shall appear and must provided for each cell:

<img width="131" height="115" alt="image" src="https://github.com/user-attachments/assets/944f2613-22c1-4893-a74b-517399a2ac83" />

## Link the article
In "Setup" => "Flight Activity Type", the article must be linked to each flight activity where it could be used.

## Test
Using the "Finance" => "Simulate Movement" test that the article is used for member having this membership and not used for the others.

<!-- {"keywords": ["accounting","landing","how-to"], "category": "finances" } -->