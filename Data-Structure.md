Minor version number changes for additions (extensions), major version number changes for disruptive modifications.

v0.0 (under first code review)
```
repos[]
├── contributions[]
│   ├── created-at
│   ├── statement
│   └── user
├── created-at
├── dependencies[]
│   ├── locations[]
│   ├── primary-location
│   ├── title
│   └── type
├── description
├── thumbnail
├── title
├── uid
├── users[]
│   ├── permission
│   └── uid
└── visibility
```

```
users[]
.
├── avatar
├── contributions[]
│   ├── created-at
│   ├── repo
│   └── statement
├── repos[]
│   └── uid
└── uid
```


alternative
```
.
├── body
│   ├── contributions[]
│   │   ├── created-at
│   │   ├── statement
│   │   └── user
│   └── dependencies[]
│       ├── locations[]
│       ├── primary-location
│       ├── title
│       └── type
├── meta
│   ├── created-at
│   ├── description
│   ├── thumbnail
│   ├── title
│   ├── users[]
│   │   ├── permission
│   │   └── uid
│   └── visibility
└── uid
```