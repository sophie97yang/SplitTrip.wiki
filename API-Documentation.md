**AUTH**
| Request        | Return        | Status        |
| -------------  | ------------- | ------------- |
| `GET api/auth/`| {'id': INT,'first_name':STRING,'last_name':STRING,'email':STRING,'city':STRING,'state':STRING,'balance':INT,'trips': [],'expenses_own':[]}  | 200|
|`POST api/auth/login`| {'id': INT,'first_name':STRING,'last_name':STRING,'email':STRING,'city':STRING,'state':STRING,'balance':INT,'trips': [],'expenses_own':[]} | 200 |
| `GET api/auth/logout`|{'message': 'User logged out'}| 200|
|`POST api/auth/signup`| {'id': INT,'first_name':STRING,'last_name':STRING,'email':STRING,'city':STRING,'state':STRING,'balance':INT,'trips': [],'expenses_own':[]} | 201 |

**USERS**
| Request        | Return        | Status        |
| -------------  | ------------- | ------------- |
| `GET api/users/`| {"users":[{'id': INT,'first_name':STRING,'last_name':STRING,'email':STRING,'city':STRING,'state':STRING,'balance':INT,'trips': [],'expenses_own':[]}}]  | 200|
| `GET api/users/:id`| {'id': INT,'first_name':STRING,'last_name':STRING,'email':STRING,'city':STRING,'state':STRING,'balance':INT,'trips': [],'expenses_own':[]}  | 200|


**BOOKINGS**
| Request        | Return        | Status        |
| -------------  | ------------- | ------------- |
| `GET api/bookings/all`| {"bookings":[{'id':INT,'name':STRING, 'category':STRING,'city':STRING,'state':STRING,'price':FLOAT,'description':TEXT,'rating':FLOAT,'contact_info':STRING,'website':STRING,'features':STRING,'opening_hour':STRING,'closing_hour':STRING,'image1':STRING,'image2':STRING,'image3':STRING,'lat':FLOAT,'lng':FLOAT}]} | 200 |

