# Economy Assistant Privacy Policy

**Effective Date:** November 2, 2026  
**Last Updated:** December 1, 2026

This Privacy Policy explains how **Economy Assistant** ("the Bot," "we," or "our") collects, processes, stores, and uses information in connection with **The Spike Cross Discord server** ("the Server").

Economy Assistant is a private, multifunctional Discord bot intended exclusively for use within the Server. Its features include a multiplayer Mafia game, player progression, virtual economy management, moderation tools, role management, automated AFK notifications, games, and administrative utilities.

The current version of this Privacy Policy is available through the Bot's `/help` command and the prefix `help` command, where it appears as a clickable **Privacy Policy** field. A link is also provided in the confirmation prompt and completion response for `/delete-my-data`.

**Privacy Policy link:**  
https://github.com/kairos-lover123/Economy-Assistant/blob/main/PP.md

By interacting with the Bot or participating in Server activities involving its features, users may have relevant Discord information processed as described below.

## 1. Information We Process

Economy Assistant processes information provided through Discord's API and information generated through users' interactions with the Bot. Depending on the functionality involved, this may include:

### Discord account and membership information
- Discord user IDs
- Usernames, global display names, and server-specific display names or nicknames
- Profile pictures and avatar identifiers
- Server and channel IDs and names
- Role IDs and role assignments
- Server membership information
- Account creation and server joining timestamps, where available and relevant

This information is used to identify members, enforce permissions, manage gameplay, display profiles, and operate community features.

### Message and interaction information
The Bot may process:
- Message IDs and author IDs
- Message content and timestamps
- Message edits, where relevant
- Mentions and reply relationships
- Attachments and embedded content
- Reactions and associated metadata
- Slash-command and component interactions, including submitted values and choices

Message content is processed for supported commands, automated notifications, virtual economy enforcement, gameplay activity, moderation, and authorized administrative functions.

**The Bot does not continuously maintain a permanent database of every message in the Server.** However, specific messages, user submissions, gameplay events, and authorized channel exports may be stored as described in this policy.

## 2. Message Content Processing

Economy Assistant uses Discord's Message Content functionality to support features requiring traditional message-based commands or automated responses.

### Supported commands and automated detection
The Bot processes its supported text commands and relevant commands from integrated third-party bots. For virtual economy management, it may recognize commands such as:
- `!give`
- `!money-give`
- `!pay`
- `!donate-money`
- `!give-money`

This processing determines whether economy restrictions or cooldowns apply.

The Bot also examines relevant message activity to:
- Detect when AFK members are mentioned or replied to.
- Determine when an AFK member returns.
- Process relevant Mafia discussion activity.
- Identify supported command requests.
- Detect qualifying virtual economy transactions.
- Support authorized moderation functions.

Ordinary messages inspected for these purposes are not automatically archived in a permanent message database solely because they were processed.

## 3. Multiplayer Mafia Game

Economy Assistant provides a custom multiplayer social deduction game. Players may join hosted games, receive hidden roles, perform actions, participate in discussions, vote, complete objectives, and earn rewards.

To operate the game, the Bot processes and may store:
- Participating players' Discord IDs and server display names
- Lobby participation and hosting information
- Assigned roles and factions
- Player movement and room selections
- Ability usage, targets, and cooldowns
- Voting decisions and elimination information
- Game phases and timestamps
- Game events, results, and victory conditions
- Player inactivity and gameplay restrictions

### Private gameplay information
Certain information, such as hidden roles, player actions, and ability results, is delivered through Discord direct messages or other restricted interactions. The Bot maintains internal game state to correctly resolve player actions and determine outcomes.

Authorized administrators may have access to additional gameplay information through administrative tools or stored game records.

### Gameplay logs
The Bot may generate persistent records of completed or interrupted games, including participants, role assignments, gameplay events, timestamps, and results. These records support debugging, dispute resolution, gameplay administration, and investigation of technical problems or misconduct.

## 4. Player Statistics and Progression

Economy Assistant maintains persistent player progression information, which may include:
- Total games played
- Wins, losses, and other outcomes
- Elo ratings and ranking information
- Experience points and levels
- Gameplay performance statistics
- Achievements and progression milestones
- Daily and weekly quest progress
- Gameplay inactivity records
- Participation restrictions and penalties
- Historical game information

These records are associated with Discord user IDs to preserve player progression across games and Bot restarts.

Certain statistics may be displayed publicly through player profiles, rankings, leaderboards, and game-result interfaces. Other information remains available only through authorized administrative functions.

## 5. Player Profiles, Cosmetics, and Inventories

The Bot supports customizable Mafia player profiles, cosmetic rewards, and virtual inventories. To operate these systems, it may store:
- Discord user IDs
- Owned virtual items and equipped cosmetics
- Profile backgrounds and decorations
- Selected colors, gradients, and visual settings
- Profile titles and display preferences
- Virtual item purchases and transaction records
- Vouchers and consumable items
- Customization requests

Player avatars and display names may be retrieved from Discord to generate profile images and gameplay-related visual content. Generated images may be delivered through Discord and remain subject to Discord's message and attachment storage practices.

This information is used for profile customization, virtual inventory management, rewards, and related gameplay features.

## 6. Virtual Economy and UnbelievaBoat Integration

Economy Assistant integrates with UnbelievaBoat to support the Server's virtual economy.

The Bot may process relevant economy commands, transaction confirmations, virtual currency amounts, and member identifiers.

### Economy cooldowns and restrictions
The Bot maintains persistent cooldown and restriction information, including:
- Discord user IDs subject to cooldowns
- Associated Server IDs
- Cooldown start and expiration timestamps
- Role-based cooldown configurations
- Maximum permitted transfer amounts
- Authorized members and roles
- Applicable channel restrictions

This information is used to enforce Server economy rules and prevent members from avoiding restrictions through Bot restarts or leaving and rejoining the Server.

### Virtual currency transactions
Where supported, the Bot may communicate with UnbelievaBoat's API to retrieve economy information or perform authorized virtual currency operations. Relevant Discord identifiers, transaction amounts, and transaction-related information may be exchanged as necessary to perform those operations.

These features concern virtual Server currency rather than bank accounts, payment cards, or real-world financial transactions.

## 7. Automated AFK System

Economy Assistant provides an optional automated away-from-keyboard system. Members may activate AFK using the `-afk` command, optionally including a custom message.

When activated, the Bot may store:
- Discord user ID and Server ID
- AFK activation timestamp
- Custom AFK message
- Previous server nickname and temporary AFK nickname
- Members requesting return notifications
- Messages left for the AFK member

### AFK notifications and messages
When another member mentions or replies to an AFK member, the Bot may send that person a private notification. The notification may contain the AFK member's server display name, custom message, AFK duration, and Server name.

Members may voluntarily leave messages for absent users through interactive Bot controls. These messages may include the sender's Discord ID and display name, message content, and submission timestamp. Messages are stored until delivery; if delivery fails, they may remain stored for later delivery attempts.

AFK status automatically ends when the member sends a regular message in the Server. The Bot then removes the active AFK record, attempts to restore the member's previous nickname, delivers waiting messages, and sends requested return notifications.

AFK information is persisted across Bot restarts to maintain functionality. This system does not require monitoring members' Discord online, idle, or offline presence statuses.

## 8. Role Management and Permissions

The Bot includes features for managing member permissions and role appearance, including role showcase functionality, command access restrictions, and automated restoration of role configurations.

Information processed may include:
- Member Discord IDs
- Current role assignments
- Selected showcase roles
- Temporarily adjusted roles
- Previously held roles required for restoration
- Access permissions and eligibility information
- Relevant membership or role changes

The Bot uses this information to manage supported role features and maintain configured permissions. Role configuration data may persist across Bot restarts.

## 9. Moderation and Player Reporting

Economy Assistant provides moderation and reporting utilities for authorized Server staff.

### Player reports
Following Mafia games, participants may voluntarily submit reports about other participants. A report may contain:
- Reporter and reported member Discord IDs
- Associated game identifier
- Selected report reason and written explanation
- Submission timestamp
- Evidence links, screenshots, or other supporting attachments

Reports are maintained in a restricted moderation system intended for authorized staff. Some submitted evidence may be copied into a private Discord evidence channel for review.

Post-game reporting invitations are time-limited and normally expire after one hour. Open reports remain stored while awaiting review. When a report is marked completed, its record is removed from the active reporting database, and the Bot attempts to delete associated evidence messages that it archived in the designated evidence channel.

Original messages, externally hosted evidence, or separately downloaded copies may remain available outside the Bot's direct control.

### Other moderation records
The Bot may also store member restrictions, hosting bans, gameplay penalties, economy blacklists, and administrative access configurations. These records support Server safety, rule enforcement, and abuse prevention.

## 10. Administrative Channel Exports

Economy Assistant includes a restricted administrative feature for exporting accessible message history from a specifically configured Discord channel.

**Channel exports are created only when an authorized administrator explicitly requests them.** The Bot does not continuously export or archive all Server conversations.

Depending on what Discord makes accessible when the export is generated, an export may contain:

### User information
- Discord user IDs
- Usernames and display names
- Discord discriminators, where applicable
- Avatar identifiers

### Message information
- Message IDs and content
- Message timestamps and edit timestamps
- Sender IDs and reply relationships
- Embeds
- Reactions and reaction counts

### Attachment information
- Attachment IDs, filenames, and content types
- Discord/CDN URLs
- File sizes and image dimensions, where available

The normal export process records attachment metadata and URLs rather than intentionally downloading attachment file contents.

### Server and channel information
- Server ID and name
- Server icon identifier
- Channel ID and name
- Channel category or parent
- Channel position and topic
- Channel NSFW classification

## 11. Export Storage and Distribution

Requested channel exports are generated as temporary DHT database files. The Bot temporarily stores these files on its hosting system during processing. Temporary local export files are designed to be deleted after the export attempt finishes.

Administrators may cancel an ongoing export, in which case the Bot may provide a partial export containing information processed before cancellation.

Completed or partial exports are delivered through Discord. Depending on the destination and its permissions, other members may be able to access the exported database. Server administrators are responsible for requesting exports only when appropriate and ensuring they are delivered to appropriately restricted destinations.

Editing or deleting a Discord message does not automatically update a previously generated export. Exports represent snapshots of the accessible channel history at the time of processing. Copies downloaded or redistributed by authorized users may exist independently of the Bot.

## 12. Purposes and Legal Basis for Processing

Economy Assistant processes information for Server functionality, including:
- Operating multiplayer games and resolving gameplay actions.
- Recording player statistics, rankings, experience, quests, and rewards.
- Managing profiles, inventories, and cosmetics.
- Enforcing virtual economy rules and cooldowns.
- Providing AFK notifications and delivering messages.
- Managing Server roles and command permissions.
- Processing player reports and investigating misconduct.
- Resolving disputes and maintaining gameplay logs.
- Generating authorized channel-history exports.
- Preventing abuse and unauthorized use.
- Debugging errors and maintaining Bot functionality.

The Bot is not intended to process Discord information for advertising, commercial profiling, or the sale of personal information.

Where applicable data-protection law requires a lawful basis, processing is generally undertaken for legitimate interests in operating and protecting the Server and providing its community features. Optional, user-initiated features are processed to provide the requested functionality. Other legal bases may apply where required by law.

## 13. Who Can Access Information

Access depends on the category of information and the relevant feature.

### Members
Members may access their own player information, inventories, and progression records through supported Bot commands. Other members may see information intended to be public, such as leaderboards, visible profiles, and game results.

### Authorized staff and Bot operators
Server administrators and appropriately authorized staff may access information necessary for moderation, Bot administration, gameplay oversight, and technical troubleshooting. This may include moderation reports, gameplay logs, configuration records, and authorized channel exports.

Persons responsible for operating and maintaining the Bot may require access to locally stored files, databases, and technical records. Access should be limited to individuals responsible for maintaining the service and performing authorized administrative functions.

## 14. Third-Party Services and Data Sharing

Economy Assistant operates through Discord and integrates with UnbelievaBoat.

### Discord
Discord provides the messaging, interaction, account, and server infrastructure required for the Bot. Information sent through Discord, including direct messages, generated images, reports, and exported databases, is subject to Discord's own storage and privacy practices.

Discord's Privacy Policy: https://discord.com/privacy

### UnbelievaBoat
The Bot interacts with UnbelievaBoat for supported virtual economy functions. UnbelievaBoat is an independent third-party service with its own data-handling practices.

### Hosting providers
The Bot's hosting infrastructure may process or store operational data necessary for the application to function. Hosting providers used for this purpose should be subject to appropriate data-protection and security arrangements.

Information may also be disclosed where required by applicable law or where users expressly direct an authorized disclosure, subject to applicable requirements.

**Economy Assistant does not sell personal information.** The Bot is independently operated and is not affiliated with or operated by Discord or UnbelievaBoat.

## 15. Data Storage and Retention

The Bot uses persistent storage, including local configuration files, JSON data files, and SQLite databases, to maintain operational information. Retention varies according to the purpose of each category.

### Gameplay and progression data
Player statistics, rankings, experience, inventories, customization settings, and gameplay records may remain stored while needed for continued gameplay, administration, or dispute resolution. Completed game logs may persist for technical analysis and gameplay auditing, subject to the deletion and anonymization process described in Section 16.

### Economy data
Cooldown information is maintained while applicable. Expired cooldown records may be cleared automatically or during subsequent state maintenance. Configuration records and access permissions may remain until changed or removed.

### AFK data
Active AFK information is stored until the member returns or the record is otherwise removed. Queued messages are retained until delivered or removed. Failed delivery attempts may result in continued storage. Return-notification subscriptions are cleared when the associated AFK status ends.

### Role management information
Saved role configurations may remain stored while necessary for role restoration and related functions.

### Moderation information
Open reports remain stored until processed. Completed reports are removed from the active reporting database, with associated archived evidence deletion attempted. Other restrictions and administrative records may remain for as long as necessary for their intended purposes, subject to applicable deletion requirements.

### Temporary channel exports
Temporary local export databases are designed to be deleted following the export attempt. Copies transmitted through Discord or downloaded separately are subject to their respective storage and retention arrangements.

Information is retained only insofar as necessary for the Bot's permitted functions, security, legal obligations, or other lawful purposes.

## 16. Data Deletion and Privacy Requests

### Self-service deletion using `/delete-my-data`
Members can request deletion of eligible saved Economy Assistant data directly through the `/delete-my-data` command in The Spike Cross server.

The command presents a private confirmation prompt explaining the effects and limitations of deletion. The member must confirm the request using the **Delete My Data** button. The prompt also provides a link to this Privacy Policy and directs members to Server administration for information that requires separate review.

Deletion cannot be completed while the member is participating in or hosting an active Mafia game or lobby. The member must finish or leave the game or lobby and run the command again.

When a deletion request is confirmed, the Bot removes eligible account-associated records where present. This generally includes:
- Mafia player statistics, game statistics, Elo, experience, and progression records
- Player profiles, cosmetics, inventories, and owned or equipped items
- Eligible completed order history
- AFK status, stored AFK messages, and related notification subscriptions
- Eligible account-specific command access grants
- Eligible expired reporting invitations

The Bot also attempts to anonymize the member's identifying information in completed Mafia game logs while preserving the remaining game record for other participants. Active games and lobbies are not altered.

After processing, the Bot sends a private completion response summarizing the categories removed and identifying categories that remain. The completion response also links to this Privacy Policy and provides a way to contact Server administration for a further privacy request or review.

### Information that may remain after self-service deletion
Self-service deletion does not automatically remove every record associated with a member. Certain records may be retained where they are needed for active enforcement, anti-abuse protections, open cases, or unresolved transactions. Depending on the circumstances, this may include:
- Active `!givecash` cooldowns and other active economy cooldowns
- Economy blacklists, Mafia bans, hosting bans, and other active restrictions
- Open moderation reports and associated evidence
- Active hosting cooldowns and hosting abuse records
- Active voucher-use or daily purchase restrictions
- Active hosting anti-farming restrictions
- Pending, processing, or approved custom orders that require staff handling
- Custom shop assets that require staff review or may be referenced by other users' purchases
- Expired restrictions awaiting the normal role-removal or cleanup process

Some retained records are automatically cleared when their relevant cooldown or restriction period expires. Others require staff review or normal moderation processes.

### Other information outside the Bot's direct control
Deleting Bot records does not automatically delete:
- Original Discord messages or messages sent by other users
- Discord direct messages, attachments, or generated images already delivered through Discord
- Previously downloaded or redistributed channel exports
- Old backups
- Evidence or copies held separately by staff, users, Discord, or third-party services

Completed game logs are anonymized on a best-effort basis. If a log cannot be processed automatically, it may require staff review.

### Requests to Server administration
Users may contact The Spike Cross Discord server administration to:
- Request access to information associated with their account
- Request correction of inaccurate records
- Ask for deletion of information not removed by the self-service command
- Ask for review of retained restrictions, reports, evidence, or exports
- Raise concerns about how their information is processed

Requests will be assessed in accordance with applicable law. Deletion of certain information, such as player progression, may affect the user's ability to retain previously earned rewards or statistics.

Where applicable, users may have rights to access, correct, erase, restrict, or object to the processing of their personal information, and to request portability. Users covered by the GDPR may also have the right to lodge a complaint with their relevant data-protection supervisory authority.

## 17. Data Security

The Bot's current storage implementation uses **AES-256-GCM application-level encryption** for supported persistent data, including JSON-based Bot state, gameplay-related records, and the persisted moderation-report database.

Supported data is decrypted in memory when the Bot needs to read or update it and encrypted again when saved. Encryption helps protect the contents of supported stored files against unauthorized reading or modification without the relevant encryption key.

### Access and administrative safeguards
The operator is responsible for reasonable measures appropriate to the stored information, including:
- Restricting access to the hosting control panel, files, and database records.
- Protecting encryption keys, Bot credentials, and API tokens from disclosure.
- Limiting administrative command access to authorized personnel.
- Restricting access to moderation reports and evidence channels.
- Reviewing stored files, backups, logs, and exports for information not covered by application-level encryption.
- Removing data when it is no longer required or when deletion is legally required.
- Investigating and responding to security incidents.

The Bot also relies on Discord's permissions to control access to relevant channels, messages, interactions, and administrative commands.

No electronic system can be guaranteed to be completely secure. Users should avoid submitting unnecessary sensitive information through commands, reports, or other Bot interactions.

## 18. Sensitive Personal Information

Economy Assistant is not designed to intentionally collect:
- Passwords or authentication credentials
- Government identification documents
- Payment-card information
- Bank account details
- Home addresses
- Medical records
- Other sensitive personal information unrelated to Bot functionality

However, voluntarily submitted messages, reports, screenshots, or exported channel histories may contain personal information posted by Discord users. Users should avoid including unnecessary sensitive information in AFK messages, reporting evidence, or other interactions. Administrators should handle such information carefully and remove unnecessary copies when appropriate.

## 19. Children's Privacy

Economy Assistant is not specifically designed to collect personal information from children. The Bot operates within Discord and is subject to Discord's applicable age requirements and platform policies. The Bot does not independently verify users' ages.

If a parent, guardian, or user believes that personal information has been processed inappropriately, they may contact the Server administration.

## 20. Server Scope

Economy Assistant is intended exclusively for use within **The Spike Cross Discord server**. Its processing activities are intended to support the Server's gameplay systems, community features, virtual economy, moderation, and administration.

The Bot is not intended to harvest information from unrelated Discord communities or maintain external member directories.

## 21. Changes to This Privacy Policy

This Privacy Policy may be updated when Economy Assistant's features, data collection practices, storage systems, or relevant legal requirements change. Changes may include the introduction or modification of gameplay systems, moderation features, integrations, self-service privacy tools, or administrative utilities.

The effective date at the beginning of this document identifies the current version. Where required, users will be informed of material changes.

The current policy is accessible through the Bot's `/help` and prefix `help` commands as a clickable **Privacy Policy** field. The `/delete-my-data` confirmation prompt and deletion-completion response also provide a link to this policy.

## 22. Contact

Questions, concerns, access requests, correction requests, deletion requests, and requests for review relating to Economy Assistant should be directed to **The Spike Cross Discord server administration**.

Server page:  
https://discord.com/servers/the-spike-cross-915792826929913926

Users may contact the Server's administration through Discord to request assistance concerning information processed by the Bot. Requests will be reviewed in accordance with applicable data-protection obligations and Discord's developer requirements.
