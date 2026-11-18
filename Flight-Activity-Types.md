The "Flight Activity Types" define what kind of operations are available as movement, as well as which articles may be charged. An unlimited number of flight activity types may be defined, and will appear only if certain conditions are met, for example the aircraft type is one of the accepted one, or if the current member has the required role.

If an aircraft type is defined, then only those aircrafts will be able to use this flight activity type, otherwise all aircraft types can use it. Keep in  mind that a specific aircraft can still prevent an flight activity type to appear if its list is more restrictive.

The field "Override Member" will ensure that the billing will be done toward the specified member and not to the one doing the activity. For example Sightseeing may be charged to the airport instead of the pilot.

The list of linked articles is the key to which articles can be charged, and the VAT can be overridden in that activity type. For example in Switzerland schooling doesn't charge VAT.

## The activity is not available to the aircraft
Check the following
- A "Required Aircraft Type" prevents this activity type to be displayed
- A "Role" prevents this activity type to be displayed
- If the currently used "Aircraft Type" is used on another flight activity type, then only those flight activity types with the current aircraft type will be displayed.

## Linked articles
You may Link (assign) any desired predefined article to the Flight Activity Type you are currently creating or editing. Select the article you like to add via dropdown and click "Add".

* Note 1: You may override the account plan currently assigned to this article as well as its VAT type.
* Note 2: If you haven't setup an account plan to a specific article yet, you may do this here. It is not possible to add an article with a missing account plan. Flying Fleet will display a warning.
* Note 3: It's best practice to completely preconfigure any article in "Setup" => "Articles" first, including Account Plan and VAT Type. This ensures that you can only select properly configured articles.

## Behaviour of Linked articles
Whenever you change article properties like its name or re-assign account plans or VAT Type, the article remains completely operational throughout all Flying Fleet operations.

**Exception**: Once an article is linked to a Flight Activity Type, this linked article's attributes "Account plan" and "VAT Type" will not be updated by changes you set in "Setup" => "Articles". If you notice that those changes show no effect, e.g. while testing in "Finance" => "Simulate Movements", remove the article from the linked articles list and re-assign it. 

<!-- {"keywords": ["activity","type","billing"], "category": "finances" } -->