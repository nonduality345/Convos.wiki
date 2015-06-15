# Database Design

There are 3 tables in the design of the database:

Convo:

Column Name | Type | Identity? | Nullable? | Default Value
------------|------|-----------|-----------|--------------
[Id] | BIGINT | YES, Seed = 1, Increment = 1 | NO |
[Creator] | BIGINT | | NO |
[DateCreated] | DATETIME | | NO |
[DateDeleted] | DATETIME | | YES | NULL
[DateOfLastMessage] |DATETIME | | YES | NULL
[DateUpdated] | DATETIME | | NO |
[IsDeleted] | BIT | | NO | 0
[Participant] | BIGINT | | NO |
[Subject] | NVARCHAR(140) | | YES | NULL

The [Id] Column is the primary key for this table.

The [Creator] column holds the user_id of the user who created this Convo. This column references the User table table with a foreign key constraint.

The [DateCreated] column holds the date that the Convo was created.

The [DateDeleted] column holds the date that the Convo was deleted.

The [DateOfLastMessage] column holds the date that the most recent message in the Convo was created. This is nullable because a Convo may be created without any messages.

The [DateUpdated] column holds the date that the Convo was updated (for example, if the [Subject] of the Convo was updated).

