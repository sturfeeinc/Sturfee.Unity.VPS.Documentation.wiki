_class in SturfeeVPS.Networking_


## Description 

Gamelift Server that will run _only_ on client build
Attach it to one of your gameobjects in scene while making a client build

## Public Methods

Method | Description
------------ | -------------
[Initialize](#Initialize) | Checks if all the assets for the given space are already downloaded and saved in cache
[CreateGameSessionAsync](#CreateGameSessionAsync) | Creates a Gamesession that is hosted on a dedicated server. 

<br><br>
---

### Initialize

`public void Initialize(AWSCredentials credentials, RegionEndpoint region)`

#### Description

Initializes this client using AWS Credentials to be able to use with Gamelift client API

#### Params
Name | Description
-----|----
`credentials` | AWS credentials to use the gamelift service
`region` | AWS region

<br>

---

### CreateGameSessionAsync

`public void CreateGameSessionAsync(List<GameProperty> gameProperties, string aliasId, CancellationToken token = default)`

#### Description

Creates a Gamesession that is hosted on a dedicated server.

#### Params
Name | Description
-----|----
`gameProperties` | GameProperties to include as GameSession's metadata. For example `spaceId` of a space can be set as one of the gameProperty
`aliasId` | AWS Gamelift Alias Id
`token` | Task cancellation token

<br>

---
### CreatePlayerSessionAsync

`public void CreatePlayerSessionAsync(GameSession gameSession, CancellationToken token = default)`

#### Description

Creates a Gamesession that is hosted on a dedicated server.

#### Params
Name | Description
-----|----
`gameSession` | GameSession in which the player session will be created
`token` | Task cancellation token

<br>

---
### 


