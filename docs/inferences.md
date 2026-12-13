# What the data suggests: inferences, not findings

*Started 24 November 2026. Part of [the incident pages](../README.md).*

Everything on [the findings page](findings.md) is something a person saw, with a note of who saw it
and how. This page is different. It holds reasoning: what the verified facts make more likely or
less likely, where no fact settles the question.

The rules for this page:

- Every inference names the facts it rests on, and those facts are on the findings page.
- Every inference lists what fits it, what would fit the opposite, and what would settle it.
- Nothing here is proof. Do not quote an inference as a finding.
- We make no claim about who the attacker is.

---

## Inference 1. The attack of 20 November and the older backdoor look like two operations that did not share information

*Added 4 December 2026:* this inference was written before GL.iNet's statement of 4 December that
the connections from devices to `170.39.226.219` on 20 and 21 November, which include the shells and
the folder check's answers to port 50000, were its own. By that statement, the sender of those
messages was GL.iNet, not the attacker. See [inference 9](#inference-9-glinets-statement-of-4-december-accounts-for-what-went-to-17039226219-inside-its-window-and-not-for-three-other-things).

**In one sentence:** whoever ran the 20 November attack acted as if the older backdoor was not
there, including on routers it already controlled.

### The facts it rests on

All from the routers we manage. 49 of them carry the older backdoor
([loader](older-backdoor-loader.md), [second stage](older-backdoor-second-stage.md)); 47 of those
are among the 143 routers whose cloud-client memory we saved after the attack
([attacker messages](attacker-messages.md)).

**1. Nothing in the attack mentions the older backdoor.** We searched every attacker message, every
router reply and all the text recovered from the reverse shells (147 cloud-client images, 106
shell images) for the older backdoor's files, processes and servers: `ulogd`, `urandom_seed`,
`ujaild`, `monitord`, `keep.d` and its six domain names. There is no match in any of them. The same
search finds the strings we know are there (the implant's folder path over two thousand times), so
the search works. The commands that end the reverse shells stop the attacker's own programs and
nothing of the older backdoor's.

**2. The attack was sent to routers the older backdoor already controlled.** On those 47 routers
the older backdoor's second stage was running and checking in with its server, and it can run any
command. Its operator had no need of GoodCloud to reach them. Yet the cloud handler was called on
45 of the 47, as it was on all 96 routers without the backdoor.

| | Older backdoor present (47) | Absent (96) |
|---|---|---|
| Cloud handler called on 20 or 21 November | 45 | 96 |
| Reverse shell | 0 | 23 |

**3. The attacker chose by model and firmware, not by whether the backdoor was there.** The second
row above looks like a difference, and is not one. Every reverse shell was on a GL-AXT1800 on 4.8.2
or 4.8.3, or a GL-MT6000 on 4.9.1. None of the 49 backdoored routers runs one of those builds. The
calls came in batches by model and firmware ([attacker messages](attacker-messages.md#totals)).

**4. The two use different files, different servers and different tools.** The older backdoor is a
Lua loader and a Go program, with five server names for the first and three for the second. The attack of 20 November
used a shell one-liner to `170.39.226.219`, and on one router called the KVM implant's server
([attacker infrastructure](attacker-infrastructure.md)).

### What this makes more likely

That the two are separate operations: either two unrelated parties, or one party whose two efforts
had no shared list of devices. An operator who knew it already held a router would not have needed
to exploit that router again, and would more plausibly have used or at least checked what it had.

### What fits the opposite

- **A linked operator would not need to check.** Its own server already knows which routers report
  in. Silence about the backdoor fits "unrelated" and also fits "already knows".
- **One group, two teams or two toolchains,** would look the same from the router.
- **We see only what was still in memory** when each image was saved. A command that was sent and
  later overwritten would not appear.

### What we cannot explain

On 20 of the 47 backdoored routers no attacker message was left in the cloud client's memory,
against 3 of the 96 others, although the handler's state file shows it ran. We do not know why. It
may come from when or how those images were saved. Until that is understood, the number of routers
where the folder check was still in memory (27 of 47 against 85 of 96) should not be compared
between the two groups, and we do not use it above.

### What would settle it

GL.iNet's message logs. They would show who published to these routers in the minutes the older
backdoor's files were written, between September 2025 and May 2026, and whether that publisher is
the one that published on 20 November. We have asked GL.iNet for exactly that.

---

## Inference 2. The most common command was the attacker checking for its own implant

*Added 4 December 2026:* this inference was written before GL.iNet's statement of 4 December that
the connections from devices to `170.39.226.219` on 20 and 21 November, which include the shells and
the folder check's answers to port 50000, were its own. By that statement, the sender of those
messages was GL.iNet, not the attacker. See [inference 9](#inference-9-glinets-statement-of-4-december-accounts-for-what-went-to-17039226219-inside-its-window-and-not-for-three-other-things).

**In one sentence:** on most routers the only thing we recovered was a check for the "gl-helper"
implant on the router itself, and the answer was no.

### The facts it rests on

The command, found in memory on 98 routers, lists `/etc/config/.gl` and `/etc/glinet/.cache` and
sends the listing to the attacker ([attacker messages, C1](attacker-messages.md)). Those are the
implant's folders ([the implant](gl-helper-implant.md)). Wherever the output was still in memory
the folders were absent. The command writes nothing to the router. It does not look at the network
behind the router or for any other device.

The implant existed before 20 November: the installer forum users took apart is version 63 and
removes files left by older versions of itself, and one compromised KVM downloaded it on
19 November (both Reported, on the implant page).

### What this makes more likely

That the attacker was taking stock of its implant across every device it could reach, not looking
for KVMs and not, on most routers, doing anything else that we could recover.

### What it does not tell us

Why. Three readings fit the same listing, and we cannot choose between them:

- a look before a first install on routers;
- a check of an install that had been tried and had not worked on these models;
- a sorting step, to decide which devices to open a shell on.

An empty answer on every router we could read fits a first look better than a check-up, but it is
also what a failed install would leave.

### What this does not mean for an owner

It does not mean nothing was taken. The command ran as root, and the same channel could have
carried any command. A router that was sent this check should be treated as compromised
([If you find something](../README.md#if-you-find-something)).

### What would settle it

The same logs: any message in the attacker's form to these routers before 20 November.

---

## Inference 3. The attacker tried the flaw on a few devices on 19 November, before the main wave

*Added 4 December 2026:* GL.iNet's statement of 4 December covers the main wave this inference
compares these calls with: it says the connections from devices to `170.39.226.219` on 20 and
21 November were its own. It does not cover the four calls of 19 November and does not say who sent
them. See [inference 9](#inference-9-glinets-statement-of-4-december-accounts-for-what-went-to-17039226219-inside-its-window-and-not-for-three-other-things).

*Added 24 November 2026.*

**In one sentence:** four calls on the morning of 19 November look like a trial run, about 36 hours
before the attack began in earnest.

### The facts it rests on

From GoodCloud's own Device Logs in our account
([the attack in GoodCloud's own log](goodcloud-device-log.md), findings R-37 and R-38), and from the
routers.

**1. Four devices answered `astrowarp` requests that GoodCloud did not send.**

| Time (UTC, 19 November) | Reply | `id` in the reply |
|---|---|---|
| 08:48:57 | empty `astrowarp` list | a long quoted string, the ordinary form |
| 08:49:05 | `virtual_ip_info` | a long quoted string |
| 08:49:12 | empty `astrowarp` list | a long quoted string |
| 09:33:36 | empty `astrowarp` list | the number `1`, the attacker's form |

**2. Nothing else like them exists in four days of log.** Of 1,035 `astrowarp` replies with an
ordinary `id` between 18 and 21 November, 1,032 have the request that caused them in the log.
These are the other three. In the three minutes either side of each of the four, the log holds
nothing for that device but its routine reports.

**3. Then nothing for 34 hours.** The next reply in the attacker's form, or without a logged
request, is at 20:06:29 on 20 November, the start of the main wave, after which 210 devices
answered in the attacker's form. In between, the log holds four replies of the same two shapes
(an empty `astrowarp` list, or `virtual_ip_info`), all on 20 November between 04:00 and 06:00.
Each has an ordinary `id` and its request beside it in the log, so they are GoodCloud's own
traffic: two answer the two `virtual_ip_info` messages GoodCloud itself sent in these four days
([the log page](goodcloud-device-log.md#what-ours-shows)), and two answer its
`connection_info` command. *Reworded 25 November 2026; the counts are unchanged.*

**4. The routers agree.** On three of the four devices the handler's state file was first written
within a second of the reply (the same second on two, one second earlier on the third). The fourth
is a device we have not examined. *Corrected 25 November 2026: this said "the same second" for
all three.*

**5. What we know of the three we examined.** They are three different models. Two run 4.7.0, the
oldest firmware line that has the flaw, and carry the older backdoor. The third is the one router
that was later sent a call to the KVM implant's server
([attacker messages, C8](attacker-messages.md)).

**6. The KVM side moved the same day** (Reported). The compromised KVM whose logs were published
made its first connection to the attacker at 02:35:56 UTC on 19 November and downloaded the
implant's installer a minute later ([the KVM implant](gl-helper-implant.md), finding K-15). That is
about six hours before the first router call above.

### What this makes more likely

That someone with the same access the attacker used on 20 November tried the handler on a handful
of devices a day and a half earlier: three calls within fifteen seconds whose `id` was made to
look like GoodCloud's own, then one call 44 minutes later with the plain `1` that every message of
the main wave carries. A trial, and a change of method between the first try and the second.

It also suggests the published start date is the date the attack was noticed, not the date it
began.

### What fits the opposite

- **The first three could be GoodCloud's own.** GoodCloud does send `virtual_ip_info` itself, and
  those three replies carry an ordinary `id`. Against that: every other such reply in the log has
  its request beside it, and these three have none.
- **A different party.** Nothing in the log names the sender. The three early calls and the fourth
  could come from different hands.
- **Not the first.** Our reading starts on 18 November. An earlier trial would not be in it.

### What it does not tell us

What was sent. The log holds the reply, not the request, and nothing from 19 November was left in
the routers' memory. And why those four devices: we see no common owner or network.

### What would settle it

GL.iNet's broker logs: who published to these four devices in those four minutes, from what
address, and whether the same publisher appears before 19 November.

---

## Inference 4. The older backdoor was a planned operation, and its operator had a way onto GoodCloud-bound routers more than a year before the attack

*Added 25 November 2026.*

**In one sentence:** the records show someone building and maintaining this over sixteen months,
which means someone had a working way in long before anyone else knew there was one.

### The facts it rests on

Registration and certificate records looked up by us (findings A-10, A-11), our own samples and
routers (R-18, R-28 to R-30), and the firmware history (R-5). Forum user rdizzie set out the
registration pattern, in [post 18](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/18)
and more fully in [post 50](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/50),
after acs posted the first dates in [post 2](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/2);
the dates below are from our own lookups and match theirs.

| Date | What happened | How we know |
|---|---|---|
| 5 December 2024 | The flaw first ships, in GL-MT3000 4.7.0. *Corrected 13 December 2026:* the earliest release we found it in; other models' earlier releases were not read | Verified, R-5 |
| 4 July 2025 | Three names registered in just over eight minutes at two registrars; certificates the next day | Verified, A-10, A-11 |
| 18 and 19 August 2025 | A fourth name registered; fresh certificates for all four within fifteen minutes the next morning | Verified, A-10, A-11 |
| 15 September 2025 | The first install we hold, with the loader that uses those names | Verified, R-18 |
| 15 September to 7 December 2025 | Seven installs with that loader | Verified, from the routers |
| 8 December 2025 | Two more names registered 25 minutes apart. The second stage that uses them carries the build stamp `25120821`, which reads as 8 December 2025 | Verified for the registration and the stamp; the reading of the stamp as a date is ours |
| 9 December 2025 | The first install with the loader that uses the new names, a day later | Verified, from the routers |
| 9 December 2025 to 24 May 2026 | Forty-two installs with that loader, twenty-nine of them in December | Verified, from the routers |
| 27 June and 12 August 2026 | The names' registration records are changed again: two names one second apart on 27 June, three more within eight hours on 12 August. The records do not say what changed | Verified, A-10 |
| Up to 22 November 2026 | The second stage is still checking in on every router we examined | Verified, R-30 |

Two more facts about where it landed: 48 of the 49 routers were bound to GoodCloud before their
install date, and most have no public address on the WAN side (R-18).

*Corrected 25 November 2026.* The table said thirty of the forty-two installs with the second
loader were in December. Thirty is the December count for all 49 (R-18): twenty-nine with the
second loader and one, on 7 December, with the first. The last row cited lookups that were not
yet on the findings page; they are now in A-10. The first point below said "three pairs of name
servers" as a sign of planning and "renewed a year later"; a name-server pair does not identify
an account ([attacker infrastructure](attacker-infrastructure.md#servers-of-the-older-backdoor)),
and the records show that five of the six were changed in June and August 2026, not what the
change was. The first table row said "within eight minutes"; the three registrations run a
second over that. The credit line above named post 50 as the first account of the pattern; it is
the fuller, later one.

### What this makes more likely

- **It was planned and kept up.** Names bought in sets at three registrars, their records
  changed again in sets in June and August 2026, a second build prepared the day the new names
  were registered, and installs starting the day after. This is an operation with a schedule,
  not something opportunistic.
- **Its operator had a way in by September 2025 at the latest.** Routers with no public address,
  on unrelated networks, were reached in batches of minutes. Whatever the way in was, it worked
  from outside, at scale, fourteen months before the attack of November 2026.
- **The names were ready ten weeks before the first install.** That is preparation ahead of use.
- **So the weakness that made this possible was known to someone from mid-2025.** If the way in
  was GoodCloud, as the binding dates suggest, then the flaw GL.iNet fixed on 22 November 2026 had
  been in use, quietly, for over a year.

### What fits the opposite

- **We have not shown the way in.** The binding dates and the missing public addresses point at
  GoodCloud. They do not prove it. Another route common to these routers would give the same
  picture, and GL.iNet's notice says the entry path is not established.
- **"Planned" does not mean "planned around this flaw".** The names and the builds show
  preparation of the backdoor's own servers. They say nothing directly about which weakness was
  to be used.
- **Our 49 are what we found, not the campaign.** Other owners report installs with other dates.
  The first install anywhere may be earlier than ours.

### How it sits with inference 1

Inference 1 says the attack of 20 November and this backdoor look like two operations that did
not share information. This inference does not change that. It says the older one was patient
and well prepared; the November attack was loud, used two fixed addresses and a look-alike name
registered four days earlier, and was noticed within a day. If both used the same flaw, then two
different parties found it, a year apart.

### What would settle it

GL.iNet's logs for the install windows. We have sent the 49 devices and times. If GoodCloud's
logs no longer reach back that far, the cloud's own account and credential records for
mid-2025 may: when the access that made outside publishing possible first existed.

---

## Inference 5. The attacker worked from a list of real router addresses, and the list left out 4.10 and 4.11

*Added 4 December 2026:* this inference was written before GL.iNet's statement of 4 December that
the connections from devices to `170.39.226.219` on 20 and 21 November, which include the shells and
the folder check's answers to port 50000, were its own. By that statement, the sender of those
messages was GL.iNet, not the attacker. See [inference 9](#inference-9-glinets-statement-of-4-december-accounts-for-what-went-to-17039226219-inside-its-window-and-not-for-three-other-things).

*Added 28 November 2026.* The evidence, section by section, is on
[How the attack found its targets](goodcloud-message-service.md).

**In one sentence:** the attack of 20 November was sent to routers whose full address the attacker
already had, and every firmware version it reached existed by 1 September 2026.

### The facts it rests on

- **A router's address has three parts.** It listens only on topics built from its model, its
  firmware version and its MAC address, with no wildcard (read in the GL-AXT1800 4.8.3 and GL-MT3000
  4.11.2 cloud clients). A MAC alone reaches nothing.
- **Routers announce that address.** Every report a router publishes under `/sys/` carries all three
  parts in its topic, and on each connection it also publishes to `/device/registration/<MAC>`.
- **GL.iNet's report** says the attack required control of at least one GL device connected to
  GoodCloud, and that MACs could be "enumerated in bulk" to build the topics. It does not say where the
  model and version came from.
- **The wave went group by group:** each model and firmware version in turn, the versions of one model
  within about a minute of each other, from 20:06 UTC on 20 November to 08:04 UTC on 21 November.
- **4.7 to 4.9 were hit almost everywhere; 4.10 and 4.11 not at all.** 169 of 185 devices on 4.7 to 4.9
  in our GoodCloud account answered the attacker; none of the 10 devices on 4.10 and 4.11 did, and none
  of the 10 such routers in our sweeps showed the attack. GL.iNet lists GL-MT3000 4.11.0 as affected.
- **Every version that was hit existed by 1 September 2026** in our firmware mirror; 4.11.0 first appears
  on 5 September.

### What this makes more likely

Not guessing: blind guessing needs at least 1.2 billion messages, and does not by itself explain the
group-by-group order. A list of real topics, of the kind any client allowed to subscribe broadly could
have collected, fits every point. Two forms of that list fit every router in our data:

- the routers and their models, sent under each firmware version the attacker knew for that model, from
  a version list frozen around early September; or
- every router's current version, with 4.10 and later left out.

### What fits the opposite

- A list taken from somewhere other than the routers' own traffic would leave the same pattern.
- A first form we considered, a list of routers with their versions made in August or September and gone
  stale for those that upgraded, does not fit one router: a GL-AXT1800 moved to a 4.8.4 build two days
  before the attack and was hit at the new version.
- A few routers on 4.7 to 4.9 were online and not hit; the numbers on 4.10 and 4.11 are small (10 devices
  in our account, 10 routers in our sweeps).

### What would settle it

GoodCloud's broker records: the publishes to `…/virtual_ip_info/request` from 19 to 21 November, with
the topics they named. Publishes to many topics no router listens on, one MAC under several versions,
mean the first form; publishes only to live topics mean the second. Whether the publishing client had
subscribed beyond its own topics would show how the list was collected.

---

## Inference 6. Behind Cloudflare, the older backdoor's server is nginx in front of a Go program

*Added 30 November 2026.* The observations are on
[the attacker-infrastructure page](attacker-infrastructure.md#what-the-servers-are-seen-through-their-own-protocol-30-november-2026)
and in finding A-12.

**In one sentence:** nginx passes three exact paths to a program written in Go, most likely with
the Gin web framework, which serves the second-stage files with Go's own file server.

### The facts it rests on

- Any other path, including the parent folders of the three, gets nginx's own error page with
  its version.
- On the three paths a wrong method gets HTTP 404 with the 18-byte body `404 page not found` and
  the type `text/plain`. Gin's default answer is that text, 18 bytes, sent as `text/plain`
  (gin-gonic/gin, `gin.go`). Go's own `http.NotFound` differs: it adds a line break (19 bytes)
  and sends `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff`
  (golang/go, `net/http/server.go`).
- The task reply is sent as `text/plain; charset=utf-8`, the type of Gin's text reply.
- The download answers `If-Modified-Since` with 304 for any date at or after the file's, also a
  year later. nginx's default, `if_modified_since exact`, answers 304 only for the exact date
  (nginx documentation, read 30 November 2026).
- The second stage itself is a Go program ([second-stage page](older-backdoor-second-stage.md)).

### What this makes more likely

That the operator wrote both the server and the second stage in Go, and runs a small, purpose-built
program rather than a general web application: it answers three paths and refuses everything else
with a bare 400.

### What fits the opposite

Another Go framework, or a hand-written handler, could send the same text and type. nginx set to
`if_modified_since before`, or another file server, would also answer `If-Modified-Since` loosely.

### What would settle it

The program itself, or the server's own records, from the hosting provider or Cloudflare. The
order and case of the reply headers before Cloudflare rewrites them would also narrow it.

---

## Inference 7. The operator's working clock is at UTC+5 to UTC+8, and the files say nothing more about region

*Added 1 December 2026.* Facts: finding R-60, and the loader page,
[section 14](older-backdoor-loader.md#14-observed-live-30-november-2026).

**In one sentence:** the person who set up the older backdoor worked on a clock set to UTC+8, at hours that
fit waking life only between UTC+5 and UTC+8; nothing else in what we hold points to a place.

### The facts it rests on

- **The packing machine's clock.** Both builds, eight weeks apart, were packed on a machine whose local time
  was 8 hours ahead of UTC, and the build number inside each program follows that local clock. So UTC+8 was
  that machine's working setting, not a one-off of the packing step. *Corrected 1 December 2026:* the times
  in the ZIP are when each program file was last written, not when it was packed. We tested Info-ZIP `zip`
  3.0: it stores the file's own time and writes its local-time copy with the zipping machine's time-zone
  setting. So the +8 is the zipping machine's setting, and the times date the builds (inference 8).
- **The hours of the hand-made steps.** The 14 set-up steps whose times are recorded by others (domain
  registrations, first Cloudflare certificates, packing) fall between 02:00 and 15:59 UTC. Placed in any time
  zone from UTC-12 to UTC+14, they all land between 07:00 and 23:59 local only at UTC+5, +6, +7 and +8. At UTC+8
  they fall between 10:00 and midnight. Two domain-buying sessions months apart (4 July and 8 December 2025)
  both happened between 07:25 and 08:09 UTC.
- **The infections themselves run at all hours.** The check-in server's registration times for 51 routers
  (finding R-59) fall in 35 separate batches spread over the whole day, nine of them between midnight and
  07:00 at UTC+8, and about half on a Saturday or Sunday. That looks automated, so it says little about anyone's
  working hours.
- **The hand-made steps fall on weekdays.** *Added 1 December 2026.* The set-up steps above, with the two
  times the program files were written on the servers (Friday 7 November 2025 12:26 and Tuesday 9 December
  10:26 at UTC+8), fall on seven different days, all Monday to Friday at every offset from UTC+5 to UTC+8.
  That fits a working week. Seven days is few: seven days picked at random would all be weekdays about one
  time in ten.
- **The servers keep no office hours, and the routers' timing is their own.** *Added 1 December 2026.* Our lab
  run sent beacons at 14 different hours of the day and check-ins at 6, and the answers never changed with
  the hour. Every interval the backdoor keeps (5 minutes, 2, 12, 24 and 72 hours) counts from its own start,
  so the time of a check-in seen in the field reflects when that router last started, not when anyone was at
  work (finding R-63).
- **No language other than English.** None of the authors' own text in any other language is in the eight
  programs or the loader. The loader's English has one slip, "form" for "from", four times.
- **No environment traces.** No build path, user name, locale, time-zone name or regional software mirror; the
  Go build information is removed. That removal was deliberate, so the absence argues nothing.

### What this makes more likely

That the operator, or at least the person who built and packed the second stage and registered the domains,
lives by a clock between UTC+5 and UTC+8, most likely UTC+8. The English slip fits someone for whom English is not
a first language; it fits many languages equally.

### What fits the opposite

- A machine's time zone is a setting. It can be chosen on purpose, inherited from a rented server or a ready-made
  system image, or kept by a laptop that travels.
- 14 events are few, they mix kinds of action, and a registrar's or Cloudflare's time is when its system logged
  the step. A careful operator can schedule steps for any hour.
- A false trail would look exactly like this. Nothing we hold can tell a real setting from a planted one.

### What it does not tell us

**Who the operator is.** We make no claim about it. UTC+8 alone is kept by 13 countries and territories:
mainland China, Hong Kong, Macau, Taiwan, Singapore, Malaysia, Brunei, the Philippines, central Indonesia,
Mongolia, the Irkutsk region of Russia, Western Australia and an Antarctic station (the IANA time-zone database,
release 2026f). The zones from UTC+5 to UTC+7, half-hour zones included, add 26 more countries and territories in
that database, among them Pakistan, India, Bangladesh, Myanmar, Thailand, Vietnam, Kazakhstan and parts of Russia
and Indonesia. GL.iNet, whose routers were attacked, lists its headquarters in Shenzhen and a company in Hong
Kong, both on UTC+8, and a company in the United States (its own site, read 1 December 2026). Sharing a time
zone with the operator is not evidence of a link, and we have no evidence of one.

### What would settle it

The operator's servers or hosting records (from Cloudflare, the registrars or a hosting provider), payment
records for the domains, or a sample built without the obfuscation. Debug information left in any program would
show build paths and names.

---

## Inference 8. The second stage was built by a script, one CPU type after another, and zipped on a Mac

*Added 1 December 2026.* Facts: findings R-60 and R-62, and the loader page,
[section 14](older-backdoor-loader.md#14-observed-live-30-november-2026).

**In one sentence:** the eight programs came out of a build run that did one CPU type after another at a
steady pace, and the archives were made under the user and group numbers a Mac gives its first account; none
of this says who or where.

### The facts it rests on

- **A build ladder.** Each ZIP stores the time its program file was last written. In each build the four
  files were written 21 to 24 seconds apart, in the same order both times, eight weeks apart:

  | Order | Name | CPU type | Build B, 15 October 2025 (UTC) | Build A, 8 December 2025 (UTC) |
  |---|---|---|---|---|
  | 1 | `dropbeard` | MIPS, little-endian | 02:16:38 | 13:47:56 |
  | 2 | `nftd` | MIPS, big-endian | 02:17:00 | 13:48:19 |
  | 3 | `mwan3rtmond` | 32-bit ARM | 02:17:23 | 13:48:40 |
  | 4 | `ujaild` | 64-bit ARM | 02:17:46 | 13:49:04 |

  At UTC+8 these are 10:16 to 10:17 on a Wednesday and 21:47 to 21:49 on a Monday.
- **What those times are.** We tested Info-ZIP `zip` 3.0 on a file with a set date: it stores the file's own
  last-written time, not the time of zipping, and writes the local-time copy with the zipping machine's
  time-zone setting.
- **The archive format.** All eight archives say "made by" a Unix-type system with zip version 3.0, carry
  the `UT` (time in UTC) and `ux` (Unix owner) extra fields, and give mode 755. An archive we made with the
  stock `zip` (Info-ZIP 3.0) on Ubuntu 24.04 has the same layout, so the format alone fits Linux as well as
  macOS.
- **The owner: user 501, group 20,** in all eight. On a Mac the first account created gets user 501, and
  since Mac OS X 10.5 every user's primary group is `staff`, number 20. We found no Apple document that
  states these numbers; third-party and community sources do
  ([Eclectic Light, owners and groups](https://eclecticlight.co/2018/03/22/owners-and-groups-in-the-finder-and-command-line/),
  [Apple Community](https://discussions.apple.com/thread/1287503), read 1 December 2026). On the Ubuntu 24.04
  system we tested, ordinary accounts start at 1000, there is no user 501, and group 20 is `dialout`.

### What this makes more likely

- That the builds were run by a script: four builds in a fixed order at a steady pace of about 22 seconds,
  the same eight weeks later, is what a build loop produces.
- That the archives were made on a Mac, under its first user account, with the clock set to UTC+8
  (inference 7). Go builds Linux programs for any CPU type from a Mac, so nothing in the programs argues
  against it.

### What fits the opposite

- Any system can be given a user 501 in group 20.
- Files copied or unpacked from a Mac onto another system, or built in a container that keeps the host's
  user numbers, can carry 501 and 20 [untested].
- A false trail would look the same, and nothing we hold can tell a real setting from a planted one.

### What it does not tell us

Who built the programs, or where. Macs are used everywhere, and a script can be run by anyone who has it.

### What would settle it

A sample with its Go build information left in (it records the build settings), the build machine itself,
or more archives from the same source to compare.

---

## Inference 9. GL.iNet's statement of 4 December accounts for what went to 170.39.226.219 inside its window, and not for three other things

*Added 4 December 2026.*

**In one sentence:** GL.iNet says it sent the folder check and the shells, through the router flaw its
own notice describes and with the same `"id": 1` as the last of the commands of 19 November; its
statement does not account for those commands, for the call-back to the KVM implant's server, or for
the shells left redialling.

### The facts it rests on

- GL.iNet's statement: connections from devices to `170.39.226.219` between 20 November 19:13 and
  21 November 12:57 UTC, on ports 5088, 30000–46005, 50000 or 50001, reverse shells included, were
  its own investigation and remediation (G-22). Its notice, unchanged since 26 November, still cites
  our report of one of those shells as unauthorized access (G-23).
- Everything we recovered that went to that address started inside that window, on those ports. Each
  command we recovered that started it reached the router as `127.0.0.1;<command>` in the address
  field of a `virtual_ip_info` message, with `"id": 1`. GoodCloud's log holds 455 replies with
  `"id": 1` and the request for none of them ([GoodCloud's log](goodcloud-device-log.md)).
- GL.iNet's timeline places unauthorized activity at 19 November 01:32 and its correction of the
  cloud-side attack path at 20 November 05:44. Our main wave began at 20:06 that day.
- The folder check lists the KVM implant's folders ([inference 2](#inference-2-the-most-common-command-was-the-attacker-checking-for-its-own-implant)).
- On 19 November four replies answered commands sent through the same handler that GoodCloud did not
  log; the last carried `"id": 1`
  ([inference 3](#inference-3-the-attacker-tried-the-flaw-on-a-few-devices-on-19-november-before-the-main-wave)).
- One router received, through the same handler, a command calling the KVM implant's server
  `66.245.219.252` port 8899, and had also received a folder check answering to `170.39.226.219`
  (A-6; [attacker messages, C2 and C8](attacker-messages.md)).
- Shell loops were still running or redialling on 22 and 26 November (R-13, R-42).

### What this makes more likely

- That GL.iNet was searching routers for the KVM implant: the check lists the implant's folders, and
  the main wave came after the correction GL.iNet says closed the cloud-side attack path.
- That GL.iNet's own commands, like those of 19 November, reached devices without a request in
  GoodCloud's log, since none of the 455 replies with `"id": 1` has one.
- That an owner cannot tell, from the router or from GoodCloud's log, which sender a given trace came
  from: both used the same handler, and the last command of 19 November carried the same `"id": 1`.

### What it does not account for

- The four commands of 19 November. The statement covers only its window and does not say who sent
  them.
- The call-back to the KVM implant's server, sent through the same handler to a router that had also
  received the folder check. The statement names only `170.39.226.219`.
- The shells left behind. On routers not restarted they kept offering a root shell to whatever
  answered at that address for days after the window, and the statement does not say whether or when
  they were stopped.

### What would settle it

- GoodCloud's own records of the requests behind these replies (which account or session published
  them, and when) for 19 November, for the main wave and for the call-back.
- The time the call-back to `66.245.219.252` was sent.
- Whether GL.iNet stopped the loops, and when.

We make no claim about who the attacker is.

---

## Inference 10. On routers the KVM implant was installed by hand, with its debug log on, not deployed

*Added 4 December 2026.*

**In one sentence:** the two routers in the community check's data that carry the implant were each
given it by someone running the installer in debug mode, which is not how it reached any KVM in the
same data.

### The facts it rests on

- Two router reports, of 5,497, show the implant, each the only report from that router (R-67).
- Both carry `install.log`, which the installer writes only when run with `--debug`
  ([post 90](https://forum.gl-inet.com/t/2026-11-20-gl-inet-security-notice-goodcloud-kvm-routers/73056/90),
  Reported). None of the 166 KVM reports with implant files carries it.
- The installer's reported start command, `setsid`, is absent on the GL-AXT1800 we checked (R-68), yet
  the implant was running on the GL-AXT1800 in the data. *Corrected 5 December 2026:* the missing
  command does not show that the implant cannot run on a router; a router has other ways to start a
  program.
- The GL-AXT1800's report also shows the remote shell of 20 November, open from 20:47 UTC. The GL-MT6000's
  shows no trace of the 20 November command.
- No message we recovered from routers' memory installs anything
  ([attacker messages](attacker-messages.md)).

### What this makes more likely

- That on these two routers the installer was run by a person, in debug mode, as a deliberate test,
  rather than sent out as it was to KVMs: no router in the data has the implant without the debug log,
  and no KVM has it with one.
- That on the GL-AXT1800 the implant was started by a route other than the one described, or by hand.

### What it does not tell us

Who ran it, or how they reached the router. The GL-AXT1800's open remote shell is one way in; it is
not shown to be the one used. GL.iNet says the connections to `170.39.226.219` in its window of 20 and
21 November, the reverse shells included, were its own (G-22); the report does not show what passed
through that shell. The GL-MT6000 shows no remote shell. Testing by the owner or by a researcher
would also leave a debug log. We make no claim about who the attacker is.

### What would settle it

- The two owners' own records of those routers.
- The installer's full text, to see whether any version writes `install.log` without `--debug`.
- A record of what was typed into the GL-AXT1800's remote shell.

---

## How this page is kept

An inference is removed or rewritten when a fact settles it, with a dated note saying which fact.
If you can add a fact for or against one of these, see [CONTRIBUTING.md](../CONTRIBUTING.md).
