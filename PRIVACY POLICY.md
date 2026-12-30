# Privacy Policy for the Fraily App

Last updated: 30 December 2026

## 1. Controller

Nick Lehmacher (sole trader)  
Gustavstraße 1  
90762 Fürth, Germany  
Email: nick.lehmacher@gmx.de

## 2. Summary

- Fraily is a personal memory for your professional network. You decide what you enter.
- Your data is stored on your device and, so that it survives a change of device, with Google Firebase in Frankfurt am Main, Germany.
- Fraily uses AI from OpenAI to analyse your notes. This only happens after you agree in the app.
- You can connect an AI assistant such as Claude, ChatGPT or Grok to Fraily. It only reads your data once you allow it in the app, and its provider processes what it reads.
- Fraily only stores your own skills, files for your AI assistant, if you upload them. They are stored with Google Firebase in Frankfurt am Main and go to assistants you have connected. With the network turned on, your connections can use them too unless you hold them back.
- The network, where you connect with other Fraily users, is off until you turn it on. Your connections then see your profile, never your notes.
- Fraily only collects usage statistics if you agree.
- Fraily shows no ads, sells no data and never writes on your behalf.
- You can delete your account and all data in the app at any time.

## 3. What you enter in Fraily

**Data:** Information about you (name, job, location, goal, description, your own contact details, what you are looking for and what you can offer, your answers during setup such as your role). People in your network with name, nicknames, contact details, birthday, photo, job, location, current goal, how you know each other, notes and keywords. Encounters, open threads such as promises and plans, who knows whom, groups and dates. Settings such as language, time zone and reminder time.

**Contact import:** If you bring in contacts from your address book or from a LinkedIn export file, the app reads the list on your device. It only accesses your address book once you allow access, and only during the import. Fraily stores only the contacts you choose: name and, where available, phone number, birthday and link to the LinkedIn profile. If you have agreed to the AI analysis, Fraily adds a short description and keywords based on company and position (section 6).

**Where it is stored:** on your device and also with Google Firebase (Cloud Firestore and Cloud Storage) in Frankfurt am Main, linked to your account. This keeps your data when you change devices and lets Fraily calculate your suggestions.

**Purpose:** to provide Fraily. Legal basis is Art. 6(1)(b) GDPR (contract of use).

**Retention:** until you delete the entry or your account.

## 4. Information about other people

People who use Fraily write about other people or bring them in from their address book or LinkedIn. Those people have not agreed to Fraily themselves. Therefore:

- Fraily uses this information only to show you your own notes and suggestions. Other users cannot see it. Fraily does not contact these people and does not combine what you write about them with what other users write.
- If you have turned on the network, Fraily checks for a person you open whether their email address, LinkedIn or Instagram profile belongs to someone who can be found that way (section 9). Only you see the result. The person is not told unless you send them a request.
- The legal basis is Art. 6(1)(f) GDPR. The legitimate interest is to offer you a memory aid for your professional contacts. The information stays in your account, is visible only to you within Fraily and can be deleted at any time.
- Please only write down what you need to stay in touch. Leave out particularly sensitive information, for example about health, religion, political opinions or sex life.

## 5. Account and sign-in

On first launch, Fraily creates an anonymous account with Google Firebase Authentication. A random identifier, the user ID, is enough. If you link your account with Apple or Google, Firebase also stores the identifier and the email address that Apple or Google provide. If you secure it with an email address and password, Firebase stores your email address and a hash of your password, not the password itself. Firebase sends you an email to confirm the address and to reset the password. With Apple you can hide your email address.

The provider is Google. Google also processes account data in the USA. Google LLC is certified under the EU-US Data Privacy Framework. Legal basis is Art. 6(1)(b) GDPR. The data is kept until you delete your account.

## 6. AI analysis (OpenAI)

**When:** only after you agree in the app. Without your consent nothing is sent to OpenAI, and you add encounters by hand.

**Data:** Notes that you type, paste or dictate. Voice recordings that are converted to text. The names and nicknames of your contacts, so Fraily can match people, and your name. The keywords under "Offers" and "Looking for", without names. For a contact import, the name, company and position of the contacts in the chosen list and your own keywords, so Fraily can add the job and "Offers"; not phone numbers, email addresses or birthdays. For searching by meaning, your search query and, per person, a short text without names from job, location, goal, "About", "Offers", "Looking for" and the latest notes. If a person is one of your connections, what they offer and look for in their shared profile is included too, also without names. In Fraily Pro, the notes about a person from which Fraily writes a summary. Texts that you publish in Feedback, to check them for abuse.

**How:** The app sends the data encrypted to the Fraily server at Render in Frankfurt am Main. The server forwards it to OpenAI. OpenAI does not receive your user ID. The Fraily server does not store voice recordings, it only processes them in memory. Fraily stores the results in your account. For searching by meaning these are numerical values (embeddings) per person that only the Fraily server reads; they are deleted with your account.

**Web search:** only for contacts that you add from a LinkedIn export file and whose job is missing, and only after you agree. The Fraily server sends the name and profile link to the search engine Exa.ai (Exa Labs, Inc., USA) and compares the results with that link. Only if a result clearly belongs to that profile does Fraily add the job with company, "Offers" and "Looking for" to your account; OpenAI writes the summary. The sources are publicly accessible web pages, including public LinkedIn profiles. Fraily does not store the search results themselves. To avoid unnecessary searches, the server remembers for 25 days, under an encoded value of the profile link, whether information exists, without the information and without your account. Anyone who does not want to be searched for can request this via the contact address in this policy; that block is stored permanently.

**Provider:** OpenAI Ireland Limited, with processing also by OpenAI in the USA. Transfers to the USA are based on the European Commission's Standard Contractual Clauses. According to OpenAI, data sent through its API is not used for training and is kept for up to 30 days to detect abuse.

**Legal basis:** your consent under Art. 6(1)(a) GDPR. For information about other people in your notes, section 4 also applies. You can withdraw your consent at any time in Settings under "AI analysis". The withdrawal applies from that moment on.

## 7. Connected AI assistants

**When:** only if you connect an AI assistant such as Claude, ChatGPT or Grok to Fraily and allow access in the app with the code from the sign-in page. You allow each connection separately.

**Data:** The assistant can read the data of your account described in section 3, for example people with notes, keywords and encounters, open threads, who knows whom, groups, events, your suggestions, your profile and your approved skills (section 8). With the network turned on it also reads the names of users who send you a request, whom you send one or whom you let it search for by a Fraily UID or another complete detail, your own Fraily UID, your open invitations, the name, owner and short description of your connections' skills, and those of their skills that you use. It does not receive the other details in your connections' profiles, including their Fraily UID. Fraily only hands out contact details such as phone numbers and email addresses on explicit request. With the "Read and add" permission it can also create, change and delete entries, for example when you tell it about a meeting or bring in contacts, and upload skills that only become active once you approve them. At your explicit request it can also send and answer connection requests, create invitation links and use skills of your connections.

**How:** The assistant calls the Fraily server at Render in Frankfurt am Main via the Model Context Protocol (MCP). What it reads goes to the assistant's provider, for example Anthropic, OpenAI or xAI, and is processed there under that provider's terms and privacy policy, also outside the EU. You decide which provider you connect. Fraily itself uses no AI for the connection, with one exception: in Fraily Pro, Fraily also searches by meaning for the assistant, as described in section 6, only if you have agreed to the AI analysis. For this search, entries an assistant has added also go to OpenAI, without names. Otherwise Fraily does not pass encounters, keywords and descriptions that an assistant adds on to OpenAI.

**What Fraily stores:** for each connection the assistant's name, the address the sign-in returns to, the permission, the scope and the time of your consent. Fraily stores sign-in keys only as hashes. An open sign-in expires after 10 minutes, a sign-in key after 60 days without use. What an assistant adds is marked as such in your account.

**Legal basis:** your consent under Art. 6(1)(a) GDPR, which you give with "Allow" for each connection. For information about other people, section 4 also applies. You withdraw it by disconnecting the assistant in Settings under "Connected assistants". Access then ends within one minute at the latest. What the provider has received until then stays there under its rules.

## 8. Your own skills

**What:** A skill is a set of files, such as instructions, templates or scripts, that your AI assistant uses to complete a task. You upload your own skills in Settings or through a connected assistant with the "Read and add" permission. This requires a secured account (section 5). Fraily Free offers 50 MB of storage for this, Fraily Pro 5 GB.

**How:** The app or the assistant sends the files encrypted to the Fraily server at Render in Frankfurt am Main. The server checks format, size and free storage using fixed rules and without AI. It stores the files with Google Firebase (Cloud Storage and Cloud Firestore) in Frankfurt am Main, linked to your account. It also stores the name, description, size and number of files, whether the skill came from the app or from an assistant, whether it is approved, and timestamps. Fraily does not analyse the content and does not pass it on to OpenAI.

**Recipients:** The Fraily server delivers approved skills to the AI assistants you have connected. Their providers process them as described in section 7. A skill uploaded by an assistant is only passed on once you approve it in the app under "About you". Skills uploaded in the app are approved immediately. Without the network, no other user can see your skills. With the network turned on, your connections see the name and short description of your approved skills and can use them with their AI assistants, whose providers then process them. With "Only for me" you hold a skill back (section 9).

**Please note:** Only upload files you are allowed to use. Leave out information about other people and particularly sensitive data. If it is included anyway, section 4 applies.

**Legal basis and retention:** Art. 6(1)(b) GDPR, and for sharing with connections your consent from section 9. The files are kept until you delete the skill in the app under "About you" or delete your account. If Fraily Pro ends, stored skills are kept; you can then only upload new ones within 50 MB.

## 9. Network with other Fraily users

**When:** only if you turn on the network. This requires a secured account (section 5) and an app version that already offers the network. Until then, others cannot find you.

**What your connections see:** You are only connected once both of you agree, through a request or an invitation. The other person then sees everything you have entered under "About you": photo, name, job, location, goal, description, what you offer and look for, phone number, email address, LinkedIn and Instagram, plus your Fraily UID and the name and short description of your shared skills. Fraily passes changes on to your connections. Fraily never shares notes, encounters or anything you record about others.

**How others find you:** through your Fraily UID and through details you turn on one by one: confirmed email address, confirmed mobile number, LinkedIn or Instagram. The UID consists of your name and six random digits. You get it when you turn on the network, it is valid as long as the network is on, and Fraily shows it only to you and your connections, not in search. It stays the same if you change your name; if you turn off the network, Fraily deletes it. Anyone who knows your UID can pass it on. Fraily does not check whether a name is genuine and points this out for matches found through other details. Whoever searches must know the complete detail and sees only your photo and name before you are connected. The same applies to your QR code and your link. The server does not store the search keys for the details you turn on one by one in plain text but as an encoded value. If you turn on "Be suggested to others", Fraily can show you to people you share connections with, also only with photo and name and without the reason.

**Mobile number:** If you want to be found by your number, you confirm it with a code sent by text message. Google (Firebase Authentication) sends the code and processes the number for this, also in the USA. Fraily then stores the number only for the search. If you turn this off, Fraily deletes the confirmed number.

**Invitations:** You send the link yourself. Fraily stores your account, the identifier of your entry and a random code, not the name or number of the person invited. Whoever opens the link sees your first name and photo. It works once and for no longer than 30 days; you can withdraw it.

**Skills of connections:** If you use a skill, Fraily stores which one, which version and since when, and in Fraily Free counts the new skills per month. The owner sees that you use it. Fraily does not check these skills.

**Blocking and reporting:** Fraily stores whom you block and, for a report, the reporting and the reported account, the reason and the time. Only the controller named in section 1 sees reports. The reported person is not told who reported them.

**Where and how long:** with Google Firebase in Frankfurt am Main, processed by the Fraily server at Render. Your connections have a copy of your profile in their account and on their device. If you disconnect, turn off the network or delete your account, Fraily deletes the copies; devices without internet follow at the next sync. What someone wrote down themselves before stays there. Fraily deletes declined and withdrawn requests after about 12 months. When you turn off the network, blocks, reports and counters against abuse remain until you delete your account.

**Legal basis:** your consent under Art. 6(1)(a) GDPR, which you give by turning on the network. You withdraw it in Settings under "Network" with "Turn off network". For blocking, reporting and limits against abuse, the basis is Art. 6(1)(f) GDPR.

## 10. Suggestions and notifications

Depending on your plan, the Fraily server reads your account data from Firestore once a day or once a week and calculates your suggestions. It stores them in your account and deletes suggestions older than 14 days. The server is operated by Render Services, Inc. with servers in Frankfurt am Main. Render is certified under the EU-US Data Privacy Framework. Legal basis is Art. 6(1)(b) GDPR.

If you allow notifications, Fraily stores a device token in your account. The Fraily server uses it to send at most one short note a day and five a week, such as "Two people in your network could be a good match." It contains no names. With the network turned on, at most one more note a day is added, for example for a new request, also without names. It is delivered through Expo's push service (650 Industries, Inc., USA, certified under the EU-US Data Privacy Framework) and through Apple or Google. Reminders that the app schedules itself stay on your device. You can turn notifications off in your device settings.

## 11. Server logs

The Fraily server logs technical details of each request, such as time, function called, result and IP address. The content of your notes and skills is not included. The purpose is operation, troubleshooting and protection against abuse, for example by limiting requests. Legal basis is Art. 6(1)(f) GDPR. Render keeps the logs for 7 to 30 days depending on the plan.

## 12. Fraily Pro and purchases

Purchases are handled by the Apple App Store or Google Play. We do not see payment details. RevenueCat, Inc. (USA) manages the subscription status with your user ID, the purchased products, times, status and platform. RevenueCat reports subscription changes to the Fraily server, which stores your Pro status in your account. Transfers to the USA are based on the European Commission's Standard Contractual Clauses. Legal basis is Art. 6(1)(b) GDPR. The data is kept until you delete your account, purchase records at Apple and Google according to their rules.

## 13. Usage statistics (PostHog)

Fraily only records how the app is used if you agree. You are asked once during setup and can change it at any time in Settings under "Usage statistics". It is off by default.

Recorded are, for example, app starts, screens viewed, completed setup steps with your answers (such as your role and how you heard about Fraily), the number of your contacts and whether you allowed notifications or bought Fraily Pro. Names and notes are not included, and Fraily does not record taps or on-screen text. The data is linked to your user ID so we can understand flows over several days.

The provider is PostHog, Inc. (USA), which states that it is certified under the EU-US Data Privacy Framework. Legal basis is your consent under Art. 6(1)(a) GDPR and Section 25(1) TDDDG (German Telecommunications Digital Services Data Protection Act). You can withdraw it at any time, after which the app sends nothing more. Data already recorded is kept until you delete your account.

## 14. Feedback

What you publish in Feedback, and your votes, can be seen by other Fraily users. Technically the author's user ID is included, but Fraily does not show a name. Before publishing, OpenAI checks the text for abuse (section 6). Legal basis is Art. 6(1)(b) GDPR. Posts remain until you delete them or your account.

## 15. Deleting your account

In the app under Settings, "Delete account". This deletes your Firebase account, all data of your account in Firestore and Storage including your connections to AI assistants, your skills, your network profile and the copies of it held by your connections, your person and events at PostHog, your customer record at RevenueCat and all data on your device. A Sign in with Apple authorisation is revoked. You cancel a running subscription separately with Apple or Google.

Some data disappears with a delay: PostHog deletes events in the background, backups up to two weeks later. OpenAI keeps data for up to 30 days for abuse monitoring, and Render keeps logs as described in section 11.

If you switch to an existing account on a device, Fraily deletes the previous anonymous account and its data as soon as the server has confirmed that your data is in the new account. In rare cases it remains, for example if the app is closed first, there is no connection or a subscription is attached to the old account. We then delete it on request by email.

If you no longer have the app, send us an email and we will delete your account for you.

## 16. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing (Art. 18), data portability (Art. 20) and to object to processing based on legitimate interests (Art. 21). You can withdraw consent at any time with effect for the future (Art. 7(3)). This also applies to people who are written about in Fraily. Please write to nick.lehmacher@gmx.de.

You can also lodge a complaint with a data protection supervisory authority. The competent authority is the Bavarian State Office for Data Protection Supervision (Bayerisches Landesamt für Datenschutzaufsicht), Promenade 18, 91522 Ansbach, Germany.

## 17. No ads, no automated decisions

Fraily shows no ads and does not share data for advertising. Fraily calculates suggestions automatically. They have no legal effect and do not affect you in a similarly significant way, so there is no automated decision under Art. 22 GDPR.

## 18. Security

All connections are encrypted. Only someone signed in to your account can access your account data in Firestore. Only the Fraily server reads and writes your skills, for your signed-in account and, if you share them, for your connections. The server only passes your shared profile on to accounts you are connected with. Secret keys, for example for OpenAI, are kept only on the Fraily server and not in the app.

## 19. Changes

When Fraily changes, we update this policy. The current version is available in the app and at https://github.com/NickAlexaender/FRAILY-DATENSCHUTZ/blob/main/PRIVACY%20POLICY.md.
