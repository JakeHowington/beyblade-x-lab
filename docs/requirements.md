# Software Requirements


## 1. Project Overview

Beyblade X Battle Lab is a web application designed to provide users with a comprehensive
catalog of all current Beyblade X parts and the ability to document their ownership of those parts,
create custom combinations from parts that are owned or in the catalog, and record and analyze battle data.


## 2. Project Objectives

- Provide a catalog detailing all parts and their variants
- Allow a user to specify what parts they own and the quantity of each
- Allow a user to make custom combinations based on owned items or catalog items and then store them
- Allow a user to store data from battles based on their stored combinations
- Create battle statistics based on historical battle data


## 3. Project Scope

### 3.1 MVP Scope
- Searchable and filterable Beyblade X catalog
- Personal collection management
- Custom combination creation and storage
- Manual battle recording
- Basic battle statistics
- User accounts

### 3.2 Out of MVP Scope
- Tournament organization or management
- Native iOS or Android apps
- Marketplace or trading functionality
- Viewing or sharing of other users' collections and combinations

## 4. Functional Requirements

### 4.1 Beyblade Catalog
- [BattleLab-FEAT-000] Ability to search and filter results via color, Bey type, line, part type, and manufacturer
- [BattleLab-FEAT-001] Catalog stock combinations
- [BattleLab-FEAT-002] Catalog the different variants of parts
- [BattleLab-FEAT-026] Users can view a stock combination's individual parts and see the variant of each part used in the combination

### 4.2 Collection Management
- [BattleLab-FEAT-003] Ability to track which parts from the catalog are owned and the quantity of each
- [BattleLab-FEAT-004] Ability to remove ownership of a part or decrease the quantity owned
- [BattleLab-FEAT-005] Track ownership of specific variants
- [BattleLab-FEAT-006] Ability to select items from the catalog to add to the collection
- [BattleLab-FEAT-027] Users can increase the quantity of individual part variants owned

### 4.3 Custom Combination Management
- [BattleLab-FEAT-007] Allow a user to make and store custom combinations
- [BattleLab-FEAT-008] Allow a user to pick owned or unowned parts when creating a combination
- [BattleLab-FEAT-009] Gives blade and bit Bey types, height, burst resistance, and ratchet sides, if applicable
- [BattleLab-FEAT-010] Will not allow a user to enter or store an incorrect or incomplete combination
- [BattleLab-FEAT-028] Saved combinations can be edited or deleted; doing so does not affect historical battle data
- [BattleLab-FEAT-029] Users can give combinations custom names or use the standard naming convention (blade, ratchet, bit)

### 4.4 Battle Recording
- [BattleLab-FEAT-011] Allow a user to choose opponents from stock or custom combinations
- [BattleLab-FEAT-012] Users can manually enter the finish type to get the points gained and, optionally, enter the time of the match
- [BattleLab-FEAT-013] Allow a user to view historical battle records
- [BattleLab-FEAT-014] Battle data will be separated into two stages: an overarching match that contains multiple individual rounds
- [BattleLab-FEAT-030] Invalid battle data will be rejected when entered
- [BattleLab-FEAT-031] Incorrect battle data can be edited after the initial save or completely deleted

### 4.5 Battle Analytics
- [BattleLab-FEAT-015] Show win rates for certain parts or combinations
- [BattleLab-FEAT-016] Give statistics-based combination recommendations and include the sample size since the initial data will have few rounds to examine
- [BattleLab-FEAT-017] Compare two combinations against each other initially

### 4.6 User Accounts
- [BattleLab-FEAT-018] Users can use an email address to register, access their collection, and store battle data
- [BattleLab-FEAT-019] Users without an account (guests) can still view the catalog and create a match and rounds within their browser session
- [BattleLab-FEAT-020] Users will be able to use their email to reset their password if forgotten
- [BattleLab-FEAT-021] Users can change their password after initially setting it, but doing so requires knowing their current password and having access to the email account tied to their account
- [BattleLab-FEAT-022] Users can completely delete their data while keeping their account or delete their entire account
- [BattleLab-FEAT-023] Users can optionally stay logged in on certain devices
- [BattleLab-FEAT-024] Users can change the email address associated with their account but need to verify change using both emails
- [BattleLab-FEAT-025] An admin account is meant for adding new data to the catalog via a web interface
- [BattleLab-FEAT-032] Users will be able to log in to and out of their accounts
- [BattleLab-FEAT-033] Users will receive an email verification message to authenticate their account; if their account is not verified, they will still have only the same access as a guest

## 5. Non-Functional Requirements

### 5.1 Performance
- [BattleLab-NFR-000] Catalog searching and filtering should take less than a second
- [BattleLab-NFR-001] Battle statistics should take no longer than 3 seconds for 10,000 records
- [BattleLab-NFR-002] Web pages should load in under a second
- [BattleLab-NFR-003] Adding round data to a match should take less than a second to store

### 5.2 Security
- [BattleLab-NFR-004] Users cannot view or edit other users' data
- [BattleLab-NFR-005] User passwords are stored in hashed form
- [BattleLab-NFR-006] Database credentials are not hard-coded
- [BattleLab-NFR-007] The application will prevent SQL injection
- [BattleLab-NFR-008] If the option to stay logged in is not selected, the user will be logged out after 20 minutes of inactivity
- [BattleLab-NFR-009] Protection against unauthorized login or password resets


### 5.3 Usability
- [BattleLab-NFR-010] All functions and pages will use the same format for ease of use
- [BattleLab-NFR-011] Invalid inputs will give valid input examples
- [BattleLab-NFR-012] Owned and unowned parts or variants are easily distinguishable visually
- [BattleLab-NFR-013] The web page will be responsive to support web and mobile layouts
- [BattleLab-NFR-014] Deletion or modification of sensitive data requires user confirmation via password

### 5.4 Maintainability
- [BattleLab-NFR-015] Database schemas and decisions will be documented
- [BattleLab-NFR-016] The repo will contain scripts to easily build the database and populate it with catalog data
- [BattleLab-NFR-017] New catalog entries will be able to be added via the web interface
- [BattleLab-NFR-018] Documentation will stay up to date with current production implementation

### 5.5 Data Integrity
- [BattleLab-NFR-019] Users cannot enter negative values within battle history
- [BattleLab-NFR-020] Deleted combinations will not affect historical battle data
- [BattleLab-NFR-021] Invalid data will be rejected before attempting to enter it into the database
- [BattleLab-NFR-022] Invalid data will also be rejected by the database schema
- [BattleLab-NFR-023] Failed database queries will not leave partially committed changes
- [BattleLab-NFR-024] Stored data will comply with applicable business rules


## 6. Business Rules

### 6.1 Catalog Rules
- [BattleLab-BR-000] The catalog is unmodifiable by non-administrative users
- [BattleLab-BR-001] All catalog combinations must be official stock combinations
- [BattleLab-BR-002] Takara Tomy naming will be chosen over Hasbro when applicable
- [BattleLab-BR-003] Hasbro names will be used to find the matching Takara Tomy version
- [BattleLab-BR-004] The catalog will track variants of each part, not just the parts themselves

### 6.2 Collection Rules
- [BattleLab-BR-005] Collection quantities are never negative
- [BattleLab-BR-006] If a user removes a part or sets its quantity to zero, it will be removed from the collection
- [BattleLab-BR-007] Users can track the ownership and quantities of specific part variants, not just the parts themselves
- [BattleLab-BR-008] Users can view ownership of parts to have a high-level view of owned items

### 6.3 Combination Rules
- [BattleLab-BR-009] Users can create combinations using parts they do not own
- [BattleLab-BR-010] All combinations must contain a bit
- [BattleLab-BR-011] BX/BX Infinity combos must all contain a blade, ratchet, and bit
- [BattleLab-BR-012] UX combinations must all contain a blade, ratchet, and bit
- [BattleLab-BR-013] UX Infinity combinations must contain only a blade and bit
- [BattleLab-BR-031] No UX Infinity blade can use a ratchet-integrated bit
- [BattleLab-BR-014] CX combinations must contain a lock chip, main blade, assist blade, ratchet, and bit
- [BattleLab-BR-015] CX Infinity combinations must contain a lock chip, over blade, metal blade, assist blade, ratchet, and bit
- [BattleLab-BR-016] BX/BX Infinity, UX, UX Infinity, CX, and CX Infinity rules are not interchangeable
- [BattleLab-BR-017] Combinations' Beyblade types (Attack, Defense, Stamina, Balance) are determined by the bit
- [BattleLab-BR-030] If a bit is ratchet-integrated, then it counts as a ratchet and bit in a combination
- [BattleLab-BR-033] If a blade can only accept simple type ratchets then normal ratchets can not be used in a combination

### 6.4 Battle Rules
- [BattleLab-BR-018] Battle records will not be affected by changes to collections or combinations
- [BattleLab-BR-019] Battle records cannot contain negative values
- [BattleLab-BR-020] Battle records can be manually entered
- [BattleLab-BR-021] Battle records will be limited to two Beyblades
- [BattleLab-BR-022] Draws are allowed; a round does not need a winner, but a full match must have one
- [BattleLab-BR-023] If a user has enough parts for a mirror match, it is allowed
- [BattleLab-BR-024] Points are determined by the official Takara Tomy ruleset
- [BattleLab-BR-025] Matches can have custom limits for the number of points needed to win, but the points gained from finishes cannot be customized
- [BattleLab-BR-026] When recording new battles, users will need to have Beyblades available, but historical Beyblades will be kept in the record
- [BattleLab-BR-027] Guests recording battles will be able to create two combinations to use, but users will need to own the parts to make a combination

### 6.5 Account Rules
- [BattleLab-BR-032] Users' data will not be accessible by other users
- [BattleLab-BR-028] User passwords will be hashed, not stored as plain text
- [BattleLab-BR-029] Non-users will be able to view the catalog but not use the collection or store historical battles

## 7. Technical Constraints
- [BattleLab-TC-000] The chosen database management system is PostgreSQL
- [BattleLab-TC-001] The web will be the way to access the application
- [BattleLab-TC-002] Phones will be supported via a responsive web interface

## 8. Future Enhancements

- [BattleLab-FE-000] Automated battle recording using computer vision
- [BattleLab-FE-001] AI-recommended combinations
- [BattleLab-FE-002] Cataloging all items, such as launchers, stadiums, etc.
- [BattleLab-FE-003] AI battle outcome predictor
