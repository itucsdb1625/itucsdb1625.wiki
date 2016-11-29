#Tweets Page#

Hello,

What I've done & what I am planning to do is listed below...

Whole plan (for now):
- Users can tweet with only text.
- Users can tweet with text and a picture.
- Everyone can list all the tweets that are posted.
- Users can search tweets
- Users can edit tweets.

#**Milestones 1 & 2**#

##Some sample pages are created with simple template##

- **Home page :** Homepage consists of all pages including mine.

![Home page](https://s15.postimg.org/6ov00g6bv/Ekran_Resmi_2016_10_18_16_59_17.png)

**Also in main navigation menu**

![Navigation Bar](https://s16.postimg.org/d81hpps1h/Ekran_Resmi_2016_10_18_17_10_28.png)

- **Tweets Page :** All actions with tweets will be listed under this page.

![Tweets Page](https://s15.postimg.org/rn15yj66j/Ekran_Resmi_2016_10_18_16_59_31.png)

- **All Tweets Page :** All tweets from all users will be listed under this page.

![All tweets page](https://s14.postimg.org/57u342xsx/Ekran_Resmi_2016_10_30_21_21_29.png)

- **Add Tweet Page :** Users are now able to tweet! On the other hand, there is no login page for now. So we can't know who is tweeting. For now tweets table don't have sender_id property.

![Add tweet page](https://s15.postimg.org/4o91tczkb/Ekran_Resmi_2016_10_18_16_59_47.png)

#**Milestones 3 & 4**#

**Adding, listing, editing and deleting tweets all merged into one page: Tweets Page.**

![Tweets Page](https://s4.postimg.org/u2ohl2gvh/Ekran_Resmi_2016_11_03_14_01_38.png)

By choosing radio button next to tweet, anyone can delete or edit his/her tweet. After selecting tweet, user can immediately remove selected tweet by pressing **"Delete Selected Tweet"** button. If user wants to edit then have to select **"Update Selected Tweet"** button, then user will be directed to Editing tweet page, shown as below.

![Edit Tweet Page](https://s14.postimg.org/dsd13vkoh/Ekran_Resmi_2016_11_03_14_10_21.png)

After changing the content, tweet will be updated by pressing **"Update Tweet!"** button.

#**Milestones 5**#

Now tweets are posted only by logged in user. If no one is logged in, system won't allow you to tweet anything.

Date also added to tweets!

![Tweet page](https://s22.postimg.org/tdu2qdw8h/Ekran_Resmi_2016_11_29_16_19_28.png)

Tweet table now has a foreign key that references from registered users. This attribute holds the ID of the tweet owner.

![Tweet table](https://s22.postimg.org/slrer6s1d/Ekran_Resmi_2016_11_29_00_04_06.png)

While printing tweets to the screen, tweets are joined with users to get the user name and surname from tweet owner ID.

![Join users & tweets](https://s22.postimg.org/68jo4dr3l/Ekran_Resmi_2016_11_29_00_03_49.png)

_Navigation menu is a sample block, we are planning to modify it in the future._



