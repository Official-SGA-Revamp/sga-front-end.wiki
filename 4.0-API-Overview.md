# REST Endpoints

**You should only send and receive JSON.**

These are the endpoints accessible to the front-end.

Both front-end and backend developers will need **communicate** for this to work. Front-end devs must realize that backend devs can't just "make" endpoints available. Backend devs must figure out how to provide the resources to allow for a front-end feature to work.

If it's "Not yet implemented" ask a backend dev to implement it!

# Endpoints

## /meet-teams/bio

Not yet implemented

## /contact-us/comments

#### Create (POST):
```
// Request
{
    "board_email": <string>,
    "description" : <string>,
    "unix_timestamp" : <int>,
}

// Response
// TODO: Document Response
```
#### Read (GET)

* Won't Do.

#### Update (PUT)

* Won't Do.

#### Deleted (DELETE)

* Won't Do.


## /contact-us/corse-concerns

#### Create(POST):

```
// Request
{
    "Course-number": <string>,
    "Professor-name": <string>,
    "Complaint-Nature": <string>,
    "Concern-Description": <string>,
    "Peer-Concerns": <string>,
    "Spoken-to-Professor": <string>,
    "solution":<string>,
}

// Response
// TODO: Document Response
```

#### Read (GET) :

```
// Request
{
    "cwid" : <string>,
    "description" : <string> 
}

// Response
// TODO: Document Response
```

#### Update (PUT)

* Won't Do. 

#### Deleted (DELETE)

* Won't Do.


## /food-allocations

Not yet implemented