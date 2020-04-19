# Outcomes / Success Criteria
* The tool should be easy to use, with as many opportunities to simplify setup and execution of a campaign as possible.
* The GM should be able to communicate with the players, and the players with each other, via text.
* Campaign setup should be as lightweight as possible, with as many opportunities to add live story, characters, and items as possible.
* Campaigns should be persistent with the ability to resume play without losing progress or content.
* Players should have all the tools at their disposal to participate in a campaign.
* Players should be able to interact with the world around them as freely as possible, but also fall into a turn-based sequence at the GM's discretion.

# Features
* ENABLER: Test bed
* ENABLER: Server/DB
* ENABLER: State management
* Account setup/login
* Main menu
* Campaign setup
* Campaign session execution
* Live GM interface
* Live player interface: general actions
* Live player interface: content actions
* Session chat
* NPC interaction
* Combat
* Campaign persistence
* Campaign conclusion
* GM control of player actions
* Player character customization
* Player character advancement
* Map creation
* Content catalog

# Conceptual Architecture

## Tech Stack
* AWS DynamoDB - Database layer
* AWS Lambda - Server functions
* AWS SNS - Server pub/sub messaging
* AWS Cognito - User pool/authentication
* AWS API Gateway - API and Web Socket
* Vue - Client MVVM and CLI
* Vuex - State management
* Axios - API invocation
* Socket.io - Web Socket invocation
* Bootstrap - CSS
* Jest - Unit testing

## Database layer
* Account: Includes references to PCs created by the account and open games (including player/GM status)
* Character: Includes stats, inventory, spells, etc.
* Player: Inherits Character via FK and adds additional character sheet details
* PlayerType: Includes class-specific details and leveling
* Object: Can't interact with plain objects
* Item: Can interact with items, inherits Object via FK
* Action: Maybe divide into Skill, Stance, Attack, Spell?
* Location: Includes references to other locations
* Game: Includes references to all existing game content, including player/NPC positions and possibly dialog

## Server layer
* DAO functions
* Game functions: Includes initiation, save, load, join, leave
* Account functions: Includes moderation (block, ban, etc.)
* Content catalog functions

## Client functions
* API invocation
* Client state management
* AWS Cognito services (login/register)

## General interfaces
* Home: includes account creation and game search
* My games
* Help pages

## Client (GM) interface
* Game creation
* Game mission control: includes current state of game, pending player actions, chat, and content control

## Client (PC) interface
* Player character creation
* Game: includes current state of game, available actions, and chat
* Player character: includes character sheet data