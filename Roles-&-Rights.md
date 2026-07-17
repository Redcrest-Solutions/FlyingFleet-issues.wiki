Flying Fleet access rights works on the concept of roles. Member can have any number of roles (from 0 to many), and the roles themselves act as "additive" right access. That means that a role can only give new right and never remove one.

Within the role definition ("Setup" => "Role Types"), a few information like the name of the role, a maximum number of reservations open, MFA requirements and a link to a mailing list can be provided.

Under that, 2 blocks allows to give access either via a right (by choosing one or more rights a given person will receive) or via giving direct access to a particular page.

<img width="853" height="526" alt="image" src="https://github.com/user-attachments/assets/05b6cc6c-89dd-4f79-a28f-1d77d28e6b94" />

Giving access via a right usually give access to more than simply one page, and will include the person in the workflows in case of notifications. When a right appears in the list of given rights, it's possible to check which pages are linked to a given right

Giving access via a page will give only access to that particular page, without adding the person to any notification group. To give access to a page, simply select the page from the drop down. Pages are listed with their menu title.

## Special rights
- If a person doesn't have at least once the right "User", then this person will not be able to login.
- The "Guest" right should not be given to anyone beside the default guest user used by the system for external movements and more.
- The "Super Administrator" right offers a full access to all functionalities of the software and basically every rights. This right should not be given to too many people.

## Rights escalation
While developing the software we tried to prevent users to escalate from an administrator role to a super admin role. Either by impersonate the super admin or by giving him/herself the super admin role. While such scenario should never happen, some people may be tempted to try.

## Difference between administrator and super administrator
The difference between the 2 rights is in our opinion that the administrator should be able to manage daily operation but not change setup of the system. Therefore many pages allowing changing base data are not accessible to administrators while everything is available to super administrators.

## Direct access to a given person
Flying Fleet works with the so called RBAC logic (Role-Based Access Control). No rights are directly given to an individual, instead rights are linked to a role which can then given to a person. Giving access directly to a person is in our opinion a long term maintenance issue, and therefore will not be implemented.

<!-- {"keywords": ["roles","role","right","rights"], "category": "access" } -->