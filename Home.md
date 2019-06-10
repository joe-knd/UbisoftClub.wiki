# Welcome to the UbisoftClub wiki!


## Prerequsites:

this demo needs net core 2.2 to run, if a deployment package is generated, it could include all the files necessary to run without the net core (self contained package)

## How to run:

the first thing to do is clone this repo and then open a terminal or a powerShell (windows)
change to the directory where you have cloned the repository, and go to the folder "Ubisoft.Club.Api" inside the Source folder

execute the command

`dotnet restore`

when finished execute

`dotnet run`

if you are in Windows and have visual studio you can open the solution and hit F5, this will restore the nuget packages, compile and run.

depending on how you run the microservice the port could change, using dotnet will be http://localhost:5000 if is with visual studio will be another http://localhost:62072, we will set this url as the base url for the feedback api

to run the tests you only need to do 

`dotnet test` 

or run the test inside visual studio



## how to use it:

there are a couple methods to create and to retrieve the feedback
the list of the methods available are:

### POST 
<BaseUrl>/api/Feedback

is expected to provide as a header the userId as "Ubi-UserId", is an string
also is expected to provide a json body with the following schema

`{
	sessionId: "43B5BB82-AC62-4029-B66B-0BE295D2045D",
	Rate: 3
}`

where the sessionId is a Guid from the current game session and the Rate is the rate given by the user.
when the method is completed it will return an schema like this:

`{
    "id": {
        "timestamp": 1560141925,
        "machine": 13591832,
        "pid": 1000,
        "increment": 14809312,
        "creationTime": "2019-06-10T04:45:25Z"
    },
    "sessionId": "43b5bb82-ac62-4029-b66b-0be295d2045d",
    "userId": "Gabe32",
    "rate": 3
}`

Is important to clarify that the id is a complex number that is handled internally by liteDb.
Also, it won't let you create another feedback with the same user and the same sessionId

### GET
<BaseUrl>/api/Feedback/GetAllFeedback
<BaseUrl>/api/Feedback/GetAllFeedback/<rate>

these methods will return all the feedback available without considering the user (it won't be necessary to specify the header for the user)
these methods are pretty similar, it will return the last 15 records available (if exists), the difference is that in the second format of the url we specify in <rate> the filter by rate that we want to return, if we specify 5, it will return all feedbacks from all user users with rate 5

the return will be a similar json like the one when a feedback is being created, but it might contain multiple documents depending on how many feedbacks we have in the database.

`[
    {
        "id": {
            "timestamp": 1560141808,
            "machine": 13591832,
            "pid": 1000,
            "increment": 14809311,
            "creationTime": "2019-06-10T04:43:28Z"
        },
        "sessionId": "43b5bb82-ac62-4029-b66b-0be295d2045c",
        "userId": "Joe-x",
        "rate": 3
    },
    {
        "id": {
            "timestamp": 1560141925,
            "machine": 13591832,
            "pid": 1000,
            "increment": 14809312,
            "creationTime": "2019-06-10T04:45:25Z"
        },
        "sessionId": "43b5bb82-ac62-4029-b66b-0be295d2045d",
        "userId": "Gabe32",
        "rate": 3
    }
]`

### GET (cont.)
<BaseUrl>/api/Feedback
<BaseUrl>/api/Feedback/<rate>

it will apply the same situation as the other two gets but this is only for the current user specified in the header as "Ubi-UserId"



# Designs

## Database

I'm using LiteDB that is like mongoDB but it works as an small library (dll) that reads, writes and updates a file in your file system and it doens't need anything else to run.
I choose this db engine to avoid the necesity to install a server or setup a database in cloud or something, is simple, and is free.

also I've decided to use a noSql database because the purpose of the solution doesn't need anything like sql databases, it could be to much and given that we could have a lot of records, it is more efficient a NoSql estrategy, it could be eslay changed to MongoDB later

you can check the product page here https://www.litedb.org/

it was necessary only one collection in the database and the structure is like this

    {
        "id": ObjectId,
        "sessionId": Guid,
        "userId": string,
        "rate": int
    }

## Code

the solution is based in net core asp.net mvc web api template, use a multilayer architecture and implements dependency injection instead of instanciate the objects. this allow us to write unit tests eslay.

## Unit test
Some unit tests were added, however there is a improvement there cause can be added more scenarios and more tests for other modules, due to the short time I had to get this to work was impossible for me (I had only a day and a half due to other commitments that I already had)

please take a look to the code and share with me any doubts, questions, opinions and of course I'm open to feedback.


