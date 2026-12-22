# Door 12 · The Impostor Playbook

From Door 12: Impostors ("Someone is wearing your face"). https://www.codespect.net/advent/door-12

To your users:
- [ ] SPF lists every service that sends mail for your domain, nothing else
- [ ] DKIM signing on for each
- [ ] DMARC at p=reject (start at p=none, read reports, tighten)
- [ ] Non-sending domains get SPF "-all" and DMARC p=reject
- [ ] Every tool that can email users has hardware-key 2FA and few admins
- [ ] Watch lookalike domains, have a takedown contact
- [ ] Website says where official announcements come from
To your team:
- [ ] Meetings only through links from your own calendar or tools
- [ ] Nobody installs anything during a call
- [ ] Money, signing, key or access requests confirmed on a second channel (call a number you already have)
- [ ] A team phrase or question a deepfake can't know
- [ ] Urgency is a reason to slow down
- [ ] Anyone can say "let me verify that" to anyone, including the CEO