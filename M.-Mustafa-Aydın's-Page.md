## Page related to M. Mustafa Aydın's work

This page has been created to give information about my page's progress

*Which one is my work?*

- You can reach my page by clicking on "Messages" button in the navigator.

*Details of page*

- When you click on "Messages" button you will see the messages sent so far. For now time section is not working though it has a column in the database table. If there is no entry in messages, it just says "No messages yet".

- If you want to send some messages you can go "New Message" page by clicking the button below the table.

- [MS4 UPDATE] Now there are buttons for updating and deleting messages.

![Screenshot](https://s18.postimg.org/hoxhceb61/ms3.png)

***

- In this page you should give information about sender. Because session has not been implemented, this works like this.

![Screenshot](https://s18.postimg.org/6180vlbex/ms3_2.png)

***

- After pressing update button in messages page, you will be redirected here. After you did your changes, you can confirm.

![Screenshot](http://i.imgur.com/56tdWxW.png)

***
*Works Done for Milestone 5*

- In old version, there were IDs of users in messages page. Now it shows names of users instead IDs. I get names and lastnames from users table created by Berkay. To do that I updated table column FROM and TO to foreign keys referencing ID's of USERS table.

![Screenshot](http://i.imgur.com/nBrFKup.png)
![Screenshot](http://i.imgur.com/qQw6LoJ.png)

- In old version of new messages page you had to enter IDs of sender and receiver. Now we implemented login system and you don't need to identify sender. Also you can choose receiver from dropdown menu.

![Screenshot](http://i.imgur.com/iVWrl3I.png)

- Also there is a minor improvement on update message page. You can now change only message field.

![Screenshot](http://i.imgur.com/mgvTOH1.png)

*Future Improvements*

- Better look of pages.

- Better design of messages page like other messaging apps like Whatsapp. It should show all messages of one person to another in a list.