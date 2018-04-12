# Component Hierarchy

## Component Hierarchy

**SplashContainer**

**SessionFormContainer**
 - Modals:
  * Sign In
  * Sign Up

**GreetingContainer**
  * Sign In/ Sign Up
  * Link to Homepage

![session](https://github.com/anastassia-b/art-book-app/blob/master/docs/wireframes/Session.png)

**HomeContainer**
  * ProjectsIndex


![homepage](https://github.com/anastassia-b/art-book-app/blob/master/docs/wireframes/Homepage.png)

**ProjectShowContainer**
  * ProjectItem
    * ProjectItemDetails
    * ImagesIndex
    * CommentForm
    * CommentsIndex
      * CommentItem

![project](https://github.com/anastassia-b/art-book-app/blob/master/docs/wireframes/ProjectShow.png)

**ProfileShowContainer**
 * User Detail


![profile](https://github.com/anastassia-b/art-book-app/blob/master/docs/wireframes/UserProfile.png)


## Frontend Routes

|Path   | Component   |
|-------|-------------|
| `/` | `SplashContainer` |
| `/home` | `HomeContainer` |
| `/projects/id` | `ProjectShow` |
| `/users/:id` | `ProfileShow` |


