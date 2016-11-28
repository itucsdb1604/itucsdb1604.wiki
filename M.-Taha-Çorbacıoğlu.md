# Project Milestone 2

I created Sign Up page includes input bars for users' informations and sign up button.

![Sign Up](https://i.imgur.com/HxPcnnj.jpg)

# Project Milestone 4

Now, insert operation can be done by sign up form.
Registered user list is shown under sign up form.
It is used Bootstrap Dropdowns to show user list.
Delete and update operation can be done with using user list.

![milestone4](https://i.imgur.com/LPu3gKm.jpg)

# Project Milestone 5

 Userstypes Table and Foreign Key

Userstypes table which consist admin, member, guest user type and their
permisions added.

Admin, member and guest manually inserted to table. Because they are choosen by our group.

User's new variable typeid become foreign key reference to userstypes id
with on delete restrict. Which means if admin wants to delete a user type nobody should be that type.

In signup page, member types shown using join and select methods.
![5select](https://i.imgur.com/TfHQCyM.jpg)

If admin is registered than admin settings become available.
![adminsetting](https://i.imgur.com/ZYtCu6K.jpg)

Admin can changed user types permission and delete user type.
![typeoperation](https://i.imgur.com/pYKMaTo.jpg)