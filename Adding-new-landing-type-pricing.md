# Use Case => new aircraft category
We have all the pricing set for airplanes, but want to add a new special pricing for helicopters.

## Create the new article
Open the page: "Setup" => "Articles" => "Create a new Article"

<img width="817" height="617" alt="image" src="https://github.com/user-attachments/assets/0b7e76f2-e2ea-4410-8d5d-0e208d7ba728" />

After saving the new article, some fields appear under, letting define for which kind of aircraft this article is valid:

<img width="825" height="225" alt="image" src="https://github.com/user-attachments/assets/f64880e7-7362-4af5-8fa9-fb5d87b7de49" />

As we are defining it valid for heli only, then all other landing articles must be the reverse, for example:

<img width="850" height="355" alt="image" src="https://github.com/user-attachments/assets/25cf562a-4297-4b4c-a4dc-4c3577b84eaf" />

## Pricing
Once the new article is created and the old articles are set to not be used for helicopters, we can proceed to the pricing itself:
"Finance" => "Landing Pricing"

The price grid shall have a new set of fields for the newly created article:
<img width="215" height="101" alt="image" src="https://github.com/user-attachments/assets/3de867e1-f131-4415-bd4b-c00812a07caa" />

Set the price for all cells, and press "Save"

## Link this article
The system will still not use this article unless it's linked to the flight activity type.
"Setup" => "Flight Activity Type"

This page contains all the activities setup for your instance. Let's choose for example "Private flight", scroll down near the end of the page, and you shall see already some articles linked to your flight activity type, add the newly created article (Heli Landing in this example) and make sure the correct account plan / vat type is selected.

You will have to repeat this step for each flight activity type you want to support for this article.

## Test
To ensure all is setup correctly, a testing page can be used:
"Finance" => "Simulate Movement"
Type in an helicopter call sign (for example HB-ZUE) and you shall see an "Heli Landing":
<img width="855" height="533" alt="image" src="https://github.com/user-attachments/assets/58e883de-d619-44a8-95ed-361b4a1e61bc" />

In case you use an aircraft:
<img width="717" height="515" alt="image" src="https://github.com/user-attachments/assets/eae1a673-a2de-4575-b9af-5235c48147fa" />

If this works, then your are all good and you correctly setup your system. You should ideally test this for the different "Flight Types" to ensure you did not miss any link.

## Note
Make sure your article definition contains all the place holders required / wished. The place holders are in the form of ```{Something}``` where "Something" will be replaced in the bill with the corrisponding text. The list of place holders is descibed in the online help under "Articles". Usually customers use the following description for a landing: ```Landing {Weight} - {Noise} - {Aircraft} {Comment}```

<!-- {"keywords": ["accounting","landing","how-to"], "category": "finances" } -->