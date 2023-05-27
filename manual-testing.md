# Testing

### Methodology

Manual tests were applied as I was building features to ensure all features added were as fully finished as needed at their respective stages. Any bugs found were either dealt with immediately or noted in READme for future fixing. Validators of affected/changed files /pages were rechecked after each bug fix after initial validation had begun

&nbsp;
### Hover Category Column expectations and steps : button changes color when hovered over | hovered over Post button 




#### NAVBAR 
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| Logo | Logo link brings you to the home page | Clicked logo link when on different pages | PASS |
| Searchbar | Searching a title or description of an item will bring up the results of the search | Searched for various titles, keywords | PASS |
| Home | Home button takes you to the home page | Clicked Home in Nabvar on various pages | PASS |
| Items | Items dropdown features a list of categories | Clicked Categories button | PASS |
| Categories | Clicking the categories links will bring you to a page with all items relating to that category | CLicked various categories, each time the page rendered spells that had been tagged with that category | PASS |
| Commissions | Clicking the Commissions links will bring you to a page with all commissions content| CLicked link and the page rendered the commissions | PASS |
| account icon | Gives a list of options to the user and added options to admin | Clicked Account icon | PASS |
| Log In | Sign In takes you to a sign in page |  Clicked Sign In in Nabvar |PASS |
| Register | Register takes you to a register page |  Clicked Register in Nabvar |PASS |
| Logout | Logout takes you to a logout page |  Clicked Logged Out in  Nabvar |PASS |
| My Profile | Gives a list of options to the user and added options to admin | Clicked Account icon | PASS |
|ADMIN |
| Store Management | clicking this brings you to add an item page | Clicked link| PASS |
| Enquiries | clicking this brings admin to view all the enquires people have made from the contact form | Clicked link| PASS |
| FAQ | clicking this brings you to add a FAQ page | Clicked link| PASS |
Cart
| Cart icon | clicking this brings you to the cart page |
| Cart amount| Adding items to your cart displays value on the navbar | 

#### HOME PAGE
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| Shop the gallery | clicking this button takes you to all the items in the store | Clicked button | PASS |

#### FOOTER
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| Fontawesome icons | Clicking Fontawesome icons opens the respective page in a new tab, LinkedIN and Github are linked to my own pages | Clicked each icon | PASS |
| Contact Us | Clicking link opens the contact form page | clicked link |  PASS |
| FAQ | Clicking link opens the FAQ page | clicked link |  PASS |
| Sitemap /privacy policy | Clicking link opens the FAQ page | clicked link |  PASS |
| Mailchimp | Subscribing should add you to mailchimp email | added email and clicked subscribe , checked if the mailchimp user number increased | PASS |
| Irish Wildlife Trust Logo | Clicking Logo link brings you to the IWT.ie page | Clicked logo | PASS |
| Footer Logo | Footer Logo link brings you to the home page | Clicked footer logo | PASS |

#### ITEMS PAGE 
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| header displays the correct label |
| cards display correct info |
| Clicking on image field |
| sort by |
| Back to top 
| ADMIN EXTRAS |
| ACCESS| Can only be accessed by Admin |
| Add Items page |
| Edit Items page |
| Delete Items page |

#### ITEMS DETAIL PAGE
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| extra info |
| see reviews page |
| no reviews page |
| add reviews page |
|Quantity button | add and minus buttons work |
|Quantity button | cannot add -numbers or more than 99 items | 
|Update button |  | 
|Delete button |  | 
| Continue shopping |
| Add to cart |
| ADMIN EXTRAS |
| ACCESS| Can only be accessed by Admin |
| Add Items page |
| Edit Items page |
| Delete Items page |

#### COMISSIONS PAGE 
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| header displays the correct label |
| cards display correct info |
| Clicking on image field |
| Contact button |
| Back to top 
| Admin extras |
| Edit |
| Delete |

#### COMMISSIONS DETAIL PAGE
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| extra info |
| Continue shopping |
| Add to cart |
| Contact button |


#### CART
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| Cart empty Continue shopping |
| Cart with items Continue shopping |
| DETAILS FORM |
| Items displayed |
| Subtotal calculated |
| Quantity button | add and minus buttons work |
| Quantity button | cannot add -numbers or more than 99 items | 
| Update button |  | 
| Delete button |  | 
| Delivery charges |
| Delivery threshold met/unmet |
| Delivery threshold unmet |






#### FORMS 


#### REVIEWS
#### ADD A REVIEW FORM
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------|
| Relevant field and labels are displayed | 
| Form Validation EMPTY | Form validation will prompt for user action if empty form is submitted |   Try to submit empty form | PASS |
| Form Validation Only Required Fields | Form validation will prompt for user action to fill content if only title is filled |  Try to submit only title  | PASS |
| Form Validation With Image | Post Will be uploaded and user returned to homepage, default category will be general| Try to submit only title and content | PASS |
| Form Validation ALL DETAILS | Fill all details of form | User returned to homepage and post is displayed with all relavant info on home page and all extra details on the spell detail page, post appears in relavant category search | PASS |
| Dropdown menu |
| Select Image has prompt|
| Select Image Adds filename |
| Featured Button |
| Submit button |
| Cancel Button |

7&nbsp;
&nbsp;

### REVIEW FORM VIEW: REVIEWS
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|---------|
| Review form submissions are rendered for correct item |
| appear by date time |
| All fields are displayed |
| ADMIN EXTRAS |
| ACCESS| Can only be accessed by Admin |
| Delete Review page |


7&nbsp;
#### CONTACT FORM
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|--------|
| Relevant field and labels are displayed | 
| Form Validation EMPTY | Form validation will prompt for user action if empty form is submitted |   Try to submit empty form | PASS |
| Form Validation Only Required Fields | Form validation will prompt for user action to fill content if only title is filled |  Try to submit only title  | PASS |
| Form Validation With Image | Post Will be uploaded and user returned to homepage, default category will be general| Try to submit only title and content | PASS |
| Form Validation ALL DETAILS | Fill all details of form | User returned to homepage and post is displayed with all relavant info on home page and all extra details on the spell detail page, post appears in relavant category search | PASS |
| Dropdown menu |
| Select Image has prompt|
| Select Image Adds filename |
| Submit button |
| Cancel Button |

&nbsp;

### CONTACT FORM VIEW: ENQUIRIES
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|---------|
| Contact form submissions display in Admin Enquiries Page |
| Are numbered
| appear by date time |
| All fields are displayed |
| N/A is displayed if not filled |

7&nbsp;

#### FAQ FORM 
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|--------|
| ACCESS| Can only be accessed by Admin |
| Relevant field and labels are displayed | 
| Form Validation EMPTY | Form validation will prompt for user action if empty form is submitted |   Try to submit empty form | PASS |
| Form Validation Question | Form validation will prompt for user action to fill content if only title is filled |  Try to submit only title  | PASS |
| Form Validation Answer | Post Will be uploaded and user returned to homepage, default category will be general| Try to submit only title and content | PASS |
| Form Validation ALL DETAILS | Fill all details of form | User returned to homepage and post is displayed with all relavant info on home page and all extra details on the spell detail page, post appears in relavant category search | PASS |
| Submit button |
| Cancel Button |
| ADMIN EXTRAS |
| ACCESS| Can only be accessed by Admin |
| Edit FAQ page |
| Delete FAQ page | 

&nbsp;

### FAQ FORM VIEW: FAQS
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|---------|
| Contact form submissions display in Admin FAQS Page |
| ACCESS| Can only be accessed by Admin |
| Add FAQs page |
| All fields are displayed |
| N/A is displayed if not filled |
| Posts display on FAQ page |
| Ordered By Date | Posted on appears on spell detail and is true to time and date posted | posted a spell | PASS |
|CRUD FEATURES FAQS | Admin can create, read update and delete a FAQ | PASS |

#### ADD ITEM FORM 
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------
| Relevant field and labels are displayed | 
| Category Dropdown drops | 
| Form Validation EMPTY | Form validation will prompt for user action if empty form is submitted |   Try to submit empty form | PASS |
| Form Validation Only Required Fields | Form validation will prompt for user action to fill content if only title is filled |  Try to submit only title  | PASS |
| Form Validation With Image | Post Will be uploaded and user returned to homepage, default category will be general| Try to submit only title and content | PASS |
| Form Validation ALL DETAILS | Fill all details of form | User returned to homepage and post is displayed with all relavant info on home page and all extra details on the spell detail page, post appears in relavant category search | PASS |
| Dropdown menu |
| Select Image has prompt|
| Select Image Adds filename |
| Submit button |
| Cancel Button |

&nbsp;

### CONTACT FORM VIEW: ENQUIRIES
| Testing | Expected Outcome | Steps | Results | Hover |
|--------|---------|---------|---------|---------|
| Contact form submissions display in Admin Enquiries Page |
| Are numbered
| appear by date time |
| All fields are displayed |
| N/A is displayed if not filled |

7&nbsp;
| Post | Clicking the post button on a valid form publishes the spell to the home page | Clicked the Post button on a valid form | PASS |


#### CHECKOUT FORM 
| Testing | Expected Outcome | Steps | Hover | Results |
|--------|---------|---------|---------|---------

| EDIT A SPELL PAGE |
| Edit | Edit button brings you to edit a spell page | clicked on edit button | PASS |
| DELETE A SPELL PAGE |
| Delete | Delete button brings you to delte a spell page | clicked on delete button | PASS |
|COMMENTS |
| Post (COMMENTS)| Post button posts a comment and you stay on the same page | Clicked Post button after commenting in box | PASS | 
| Edit (COMMENTS)| Edit button pulls your comment into the body for you to re-edit edit a comment page | clicked on edit button | PASS |
| Update button (COMMENTS) | Comment is updated, user is brought to the home page | Posted a comment, edited it and pressed the update button | PASS |
| Delete (COMMENTS)|  Delete button brings you to the delete comment page  | clicked on delete button | PASS |
| 2nd Delete button (COMMENTS) | Comment is deleted and user is brough to the home page | Created and deleted a comment | PASS |

&nbsp;

### Hover features 
| Testing | Expected Outcome | Steps | Results |
|--------|---------|---------|---------|
| HOME PAGE |
| NAVBAR |
| Logo | Logo | -
| Magic Categories | Magic Categories button changes color when hovered over | hovered over dropdown button | PASS |
| Home | Home button changes color when hovered over | hovered over home button | PASS |
| Add Spell | Add Spell changes color when hovered over | hovered over Add Spell | PASS |
| Sign In | Sign In changes color when hovered over | hovered over Sign In  PASS |
| Register | Register changes color when hovered over | hovered over Register | PASS |
| Logout | Logout changes color when hovered over | hovered over Logout | PASS |
| SPELL DISPLAYS |
| Spell Title |  Spell Title changes color when hovered over | hovered over Spell Title | PASS |
| SPELL DETAIL PAGE |
| Edit | Post button changes color when hovered over | hovered over edit button | PASS |
| Delete | Delete button changes color when hovered over | hovered over delete | PASS |
|COMMENTS |
| Post (COMMENTS)| Post button changes color when hovered over | hovered over Post button | PASS |
| Update (COMMENTS) | Update button changes color when hovered over | hovered over Update button |PASS 
| Delete (COMMENTS)|  Delete button changes color when hovered over | hovered over delete button | PASS |
| 2nd Delete button (COMMENTS) | Delete button changes color when hovered over | hovered over delete button | PASS |
| ADD A SPELL PAGE |
| Post | Post button changes color when hovered over | hovered over Post button | PASS |
| EDIT A SPELL PAGE |
| Update | Update button changes color when hovered over | hovered over Update button | PASS |
| Delete | Delete button changes color when hovered over | hovered over Delete button | PASS |
| SIGN IN PAGE |
| Sign In | Sign In changes color when hovered over | hovered over Sign In | PASS |
| REGISTER PAGE |
| Register | Register changes color when hovered over | hovered over Register | PASS |
| LOGOUT PAGE |
| Logout | Logout changes color when hovered over | hovered over Logout | PASS |

&nbsp;

#### ERROR PAGES 
| Testing | Expected Outcome | Steps | Results |
|--------|---------|---------|---------|
| 404 |  404 Error page appears when page request does not exist | entered /help at the end of the http | PASS
| 500 | 500 Error page appears when there is a server error | Unable to test server error|
| 403 | 403 Error page appears when user tries to acces a page they are not allowed | Added edit_comment/1 to end of hhtp address when signed in as a different user than the author of the comment | PASS |


&nbsp;

#### Messaages: PASS
| Testing | Expected Outcome | Steps | Results |
|--------|---------|---------|---------|
| SIGN IN etc |
| Sign In | Sign In message appears in banner |  Signed In  PASS |
| Register | Register message appears in banner |  Registered as new User | PASS |
| Logout | Logout message appears in banner |  Logged out | PASS |
| SPELLS|
| Add Spell | Your Spell was deleted message appears | Added a spell | PASS |
| Edit Spell | Your Spell was edited message appears | Edited a spell | PASS |
| Delete Spell | Your Spell was deleted message appears | Deleted a spell | PASS |
| COMMENTS |
| Add Comment | Your Comment was deleted message appears | Added a comment | PASS |
| Edit Comment | Your Comment was edited message appears | Edited a comment | PASS |
| Delete Comment | Your Comment was deleted message appears | Deleted a comment | PASS |

&nbsp;


#### Responsiveness 
| Testing | Results |
|--------|---------|
| Navbar - goes to burger | PASS |
| footer - change to m-0 around social fontawesome icons | PASS |
| Home Page - fully responsive | PASS |
| Spell Detail Page | PASS |
| Add Spell | PASS |
| Edit Spell | PASS |
| Delete Spell | PASS |
| Edit Comment  | PASS |
| Delete Comment | PASS |
| Categories page | PASS |
| 500 | PASS | 
| 403 | PASS | 
| 404 | PASS | 

| Register | PASS |
| Loggout | PASS |
| Login | PASS |


&nbsp;

## Code Validation

### HTML
Wc3 HTML - All pages pass without error

| Home page |
| Items page |
| see reviews page |
| no reviews page |
| add reviews page with image
| add reviews page without image
| add reviews page with featured box ticked
| add reviews page without feature tick
| Items page ADMIN |
| Edit Items page |
| Delete Items page |
| Commissions page |

| Login page |
| Loggout page |
| Register page |
| My Profile page |
| Store Management page | PASS |
| ADD FAQ page |
| ADMIN Enquiries page |
| CART.HTML WITH ITEMS | PASS |
| CART EMPTY HTML | PASS |
| Contact.html | PASS |
| Enquiries.html |
| Faq page |
| add Faq page |
| edit Faq page |
| delete FAq page |




CRUD FEATURES FAQS | Admin can create, read update and delete a FAQ | PASS |
### PYTHON
Pycodestyle? - pep 8 replacement

Pep8CI - all files pass without error

Conflicts arise with pythonchecker and imported python linter in terminal. I've gone with what the terminal has suggested.

### CSS 
Jigsaw Wc3 validation - passes without error

&nbsp;

### Lighthouse 

lighthouse scores can be found here 
[Lighthouse](/docs/lighthouse/dt-add-spell.png)
[Lighthouse](/docs/lighthouse/dt-categories.png)
[Lighthouse](/docs/lighthouse/dt-categories.png)
[Lighthouse](/docs/lighthouse/dt-home.png)
[Lighthouse](/docs/lighthouse/dt-loggout.png)
[Lighthouse](/docs/lighthouse/mob-add-spell.png)
[Lighthouse](/docs/lighthouse/dt-loggout.png)
[Lighthouse](/docs/lighthouse/home-mobile-lh.png)
[Lighthouse](/docs/lighthouse/mob-categories.png)
[Lighthouse](/docs/lighthouse/dt-loggout.png)
[Lighthouse](/docs/lighthouse/mob-loggout.png)
[Lighthouse](/docs/lighthouse/mob-register.png)
[Lighthouse](/docs/lighthouse/mob-spell-detail.png)




Return to [README.md](https://github.com/rachel-o-donnell/the-witchs-cauldron/blob/main/README.md) 

#### Messaages: PASS
| Testing | Expected Outcome | Steps | Results |
|--------|---------|---------|---------|
| SIGN IN etc |
| Sign In | Sign In message appears in banner |  Signed In  PASS |
| Register | Register message appears in banner |  Registered as new User | PASS |
| Logout | Logout message appears in banner |  Logged out | PASS |
| Items|
| Add Items | Your Item was deleted message appears | Added an Item | PASS |
| Edit Items | Your Item was edited message appears | Edited an Item | PASS |
| Delete Items | Your Item was deleted message appears | Deleted an Item | PASS |
| FAQ |
| Add FAQ | Your Comment was deleted message appears | Added a comment | PASS |
| Edit FAQ | Your Comment was edited message appears | Edited a comment | PASS |
| Delete FAQ | Your Comment was deleted message appears | Deleted a comment | PASS |