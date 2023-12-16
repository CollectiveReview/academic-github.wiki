Welcome to the academic-github wiki!

# Routing
We are using next app router.
Main contents of our app is "repository", that is the research results or outputs.

```javascript
.
├── app
│   ├── (auth) // everything related to user signup or login
│   │   └── (routes)
│   │       ├── login
│   │       └── signup
│   ├── (dashboard) // User(researcher) or Group(Lab or institute) dashboard pages
│   │   ├── groups
│   │   │   └── [groupid]
│   │   │       ├── contributors
│   │   │       ├── letters
│   │   │       └── repos
│   │   └── users
│   │       └── [userid]
│   │           ├── contributions
│   │           ├── letters
│   │           └── repos
│   ├── (repository) // repository CRUD 
│   │   ├── [repoid] // each research result and literature review
│   │   │   ├── dependencies // 
│   │   │   │   └── [[...slug]]
│   │   │   └── letters // pull-request of revision to the repository
│   │   │       ├── [letterid]
│   │   │       └── new
│   │   └── repos // repostitory creation page
│   │       └── new
│   ├── api // root of all api
│   │   ├── functions
│   │   └── repos
│   └── components // reusable components to multiple pages
│       ├── custom
│       └── ui
├── assets
│   └── images
├── lib
└── public
```