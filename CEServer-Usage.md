# Using CEServer

The CEServer is useful for interacting with CENode over HTTP.

## Basic use

The server can be run simply using:
```
$ node src/CEServer.js
```
Where `src` is a directory in the root of the `cenode` project when cloned from this repository or installed using NPM.

When run, a new instance of CENode is created using the `core` and `server` models, and an agent is attached.

By default, the server runs on port 5555 with an agent named 'Moira'.

## Server arguments

The port and default agent name can be changed using command-line arguments. For example:
```
$ node src/CEServer.js Mycroft 8080
```

## Web interface

The server exposes a simple web interface that can be used to make updates to the node's knowledge base. This is accessible on the host using the same port as described above using your web browser (e.g. 'http://localhost:5555').

## RESTful API

The API contains two key methods. 

## `GET /concepts`

Returns a JSON-encoded list of CEConcept names known by the node. Example response:

```json
[
  {
    "id": "1",
    "name": "entity"
  },
  ...
]
```

## `GET /concept?id=:id`

Return more details about a particular CEConcept by providing an ID. Typically this ID might be identified by `GET`ting `/concepts` first. Example response:

```json
{
  {  
   "name":"policy",
   "ce":"conceptualise a ~ policy ~ P that is a entity and has the value A as ~ enabled ~ and has the agent A as ~ target ~.",
   "parents":[  
      {  
         "name":"entity",
         "id":1
      }
   ],
   "children":[  
      {  
         "name":"tell policy",
         "id":16
      },
      {  
         "name":"ask policy",
         "id":17
      },
      {  
         "name":"listen policy",
         "id":18
      },
      {  
         "name":"listen onbehalfof policy",
         "id":19
      },
      {  
         "name":"forwardall policy",
         "id":20
      },
      {  
         "name":"feedback policy",
         "id":21
      }
   ],
   "instances":[  
   ],
   "values":[  
      {  
         "label":"enabled",
         "targetName":0,
         "targetId":0
      },
      {  
         "label":"target",
         "targetName":"agent",
         "targetId":4
      }
   ],
   "relationships":[  
   ]
}
```

### `POST /sentences`

Submit a newline-separated list of CE sentences to the server's node's knowledge base for processing. These could be direct CE or cards for the server's node's agent to process or cards for the server's node to keep hold of for _other_ agents to retrieve and process.

For example:
```
$ curl -X POST localhost:5555/sentences -d "there is a person named Fred\nthe person Fred is married to the person Jane"
```

### `POST /cards[?agent=agentName]`

**Note: We are aware of the semantically incorrect use of `POST` for this resource. The reason is that the body of the request can be too long for standard URL parameters, as explained below.**

Retrieve cards from the server's node's knowledge base. These are returned line-separated.

If the `agent` URL parameter is not provided, then _all_ cards are returned. Otherwise, only return cards that have the agent `agentName` as `is to`. Multiple agents can be specified by comma-separating them. For example `/cards?agent=Moira,Mycroft,Agent4`.

A list of cards to _ignore_ can be sent in the request _body_. This should be a line-separated list of card names that the agent will not return as part of the response regardless of the state of the rest of the request.

For example:
```
$ curl -X POST "localhost:5555/cards?agent=Mycroft" -d "card1\ncard2\ncard3"   
```