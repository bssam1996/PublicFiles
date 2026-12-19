# Match Rush Privacy Policy

Effective date: 1 October 2026
Last updated: 19 December 2026

Match Rush (Android application ID `com.bplusplus.matchrush`) is provided by
Bassam Abozaid. This policy explains how we handle information when you use
Match Rush. For privacy questions or requests, contact
[matchrush@bplusplus.uk](mailto:matchrush@bplusplus.uk).

## Information we handle

### Solo gameplay

Solo gameplay runs on your device and does not require an account. Solo moves
and scores are not uploaded to our multiplayer game server.
The latest 100 completed solo results are saved on your device so you can view
your scores and accuracy. Removing the app's data removes this local history.

### Google accounts and guests

If you choose Google sign-in, Google authenticates you through the Android
account picker or your browser. Our Keycloak sign-in service processes the
account identifier, name, email address and email verification status made
available by Google. Match Rush stores a
Keycloak account identifier and may use the name as your in-game display name.
We use this information to create or restore your account and to link a guest
account when you request it. The app can display your verified email address in
the Account screen and store it on your device with your session. We do not
receive your Google password or request access to your Gmail messages, contacts
or Google Drive files.

Native Google sign-in also uses Google Play Integrity to check whether your
installation of Match Rush is recognized and licensed and whether the device
meets integrity requirements. Google processes app and device integrity
information, and our sign-in service verifies the resulting integrity token
alongside the Google sign-in token. We use these checks to prevent fraudulent
sign-ins and protect accounts. Browser sign-in remains available.

When guest multiplayer is available, it creates a guest account with a unique
player identifier and a generated display name. The service stores hashes of
guest session credentials to verify access. Linking a guest account to Google
preserves its player identifier and match history. A guest account without a
Google link may become inaccessible if its saved session is lost.

The current app offers account sign-in and recovery through Google.

### Multiplayer and service operation

For online play, we store information needed to run the game, including:

- Player identifiers, display names and account/profile timestamps.
- Rooms, room settings, membership, readiness and connection status.
- Match assignments, submitted moves, correct and incorrect taps, response
  times, penalties, completion status, placements and per-match statistics.
- Request timing and limits used to protect the service from misuse.

Our online and authentication services process connection information such as
IP addresses and request timestamps for service operation and security.
Technical and error logs may be kept for troubleshooting. If you contact us,
we receive your contact information and whatever you include in your message.

### Information stored on your device

The app uses secure storage on your device for authentication session information
so you can return without signing in every time. It also saves temporary Google
sign-in information to resume an interrupted browser sign-in. Gameplay and
feedback settings are held in app memory for the current session. Clearing app
data or uninstalling removes local app information. To delete your server
account, use the request process below.

The current app has no advertising, advertising identifiers or separate
advertising/analytics SDK. It does not request access to your precise location,
contacts, camera, microphone or personal photo library.

## How we use information

We use information to authenticate players, protect and recover guest accounts,
create and synchronize multiplayer rooms, process moves and results, restore
interrupted games, respond to support requests and maintain service security.
We do not sell your personal information or use it for targeted advertising.

Where applicable data-protection law requires a lawful basis, we process data
to provide the requested online game and account features under our service
agreement. Our legitimate interests include preventing abuse and keeping the
service reliable. We also process information where required by law.
When a feature requires consent, you can choose whether to use it and can withdraw
that consent by contacting us or stopping use of that feature.

## Who receives information

Other players in your room can see your player identifier, display name,
membership/readiness status and shared game results or performance information.
The game's room views do not expose your Google email address or authentication
tokens to other players.

We operate the current Match Rush multiplayer service and store its account,
profile and multiplayer records in PostgreSQL on our server. We use Keycloak
for account authentication, Google for optional sign-in and Play Integrity,
and Cloudflare to route and protect online traffic. Cloudflare can process IP addresses and
other connection information when you use online features. See
[Google's Privacy Policy](https://policies.google.com/privacy) and
[Cloudflare's Privacy Policy](https://www.cloudflare.com/privacypolicy/).

Older app versions that connect to the previous online service use Supabase for
authentication, storage and multiplayer synchronization. Accounts and match
history from that service do not transfer to the current service. You can use
the contact details below for privacy requests about either service. See
[Supabase's privacy information](https://supabase.com/privacy).

We may disclose information when required by applicable law or a valid legal
request, or when necessary to protect players and the security of the service.
Service providers may process information in countries other than your own,
subject to their applicable processing arrangements and safeguards.

## Retention and security

Account information is retained while needed to provide access and recovery.
Multiplayer records are kept as needed for room operation, reconnection, results
and service security. Personal completed-match summaries are retained for account
history after the room is removed, and are deleted when the player account is
deleted. Stored records can remain after a room expires until we delete them
through a request or service maintenance. Backups and technical logs may
remain until their configured retention periods expire. We may retain
information longer when needed for legal or security reasons.

We restrict server access using account authentication and room access rules.
The hosted service uses encrypted network connections. Local development builds
may use a developer's local network instead of the hosted service. No storage
or transmission method can guarantee absolute security.

## Your choices and deletion requests

You can play solo without creating an account, choose whether to use Google
sign-in, leave multiplayer rooms and sign out on your device. Signing out does
not delete an account. Removing app data does not delete server records.

To request access, correction or deletion of your Match Rush account and its
associated personal data, email [matchrush@bplusplus.uk](mailto:matchrush@bplusplus.uk).
For deletion, use the subject **Match Rush account deletion** and include the
Google email address associated with your Match Rush account, or your guest
player identifier if available. Do not send your Google password, authentication
tokens or other credentials. We may ask for reasonable verification before
acting to prevent someone else from deleting your account.

We handle deletion requests by email. We will process verified requests and
explain any information we must retain for a legal or security reason. This
process applies to Match Rush data. You can manage your Google account directly
with Google.
Depending on your location, you may also have rights to a copy of your data,
restriction or objection to processing, and to complain to your local privacy
regulator. Contact us to exercise applicable rights.

## Children and parents

The app does not ask players for their date of birth. If you believe a child
has provided personal information without the authorization required in your
location, contact us so we can investigate and handle a deletion request.
Parents or guardians can use the same privacy contact channel for relevant
questions or requests.

## Changes to this policy

We will update this document and its effective date when our information
handling changes. Where required, we will provide additional notice of
material changes before they take effect.

## Contact

Bassam Abozaid, Match Rush

Privacy and account deletion: [matchrush@bplusplus.uk](mailto:matchrush@bplusplus.uk).
