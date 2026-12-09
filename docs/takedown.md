# Taking down the attackers' servers: what is still up, and how you can report it

*Added 28 November 2026. Part of [the incident pages](../README.md).*

**In short:** the server used in the attack of 19 and 20 November is down; its provider suspended it
after our report. *Clarified 3 December 2026:* that the provider suspended it is the provider's own
statement, which we have not checked; what we saw is that the address stopped answering by 22 November. The older backdoor's servers are not. On 28 November all eight of them were still
answering, on six domains that are still registered and sit behind Cloudflare. We have reported all of them.
You can too, whether or not the backdoor was on your own router; owners whose routers carried it
have first-hand evidence to add. This page has everything you need: who to write to, what to write, and how to fill in
Cloudflare's form.

*Added 4 December 2026:* GL.iNet now says that the connections from devices to that server's address,
`170.39.226.219`, on 20 and 21 November, the reverse shells included, were its own investigation and
remediation ([its statement](gl-statements.md#glinets-timeline-4-december-2026)).

*Update, 29 November 2026:* all eight server names still resolved on 29 November, and none of the
six domains had a hold at its registry; `gl-inet.top` stays suspended. Details, and one community
member's reports: [update of 29 November](#update-29-november-2026).

*Update, 3 December 2026:* **three of the six domains are now on hold at their registrar, Name.com,
and no longer resolve: `adguardns.org`, `adxinsight.com` and `adsanalypro.com`. The other three,
`adguardns.com`, `openwrt-project.org` and `lede-openproject.org`, have no hold, and their four server
names still point to Cloudflare, 11 days after the names were first reported to Cloudflare.**
[Update of 3 December](#update-3-december-2026).

*Update, 4 December 2026:* **the backdoor still reaches its servers through Cloudflare. On 4 December
at 18:06 UTC our test router, which runs the older backdoor's loader, asked for its first server name
on the held domain `adguardns.org`, was told it does not exist, and five seconds later used the same
name on `adguardns.com` instead. It then received about 3 MB from a Cloudflare address. That is 12
days after these names were first reported to Cloudflare, and 6 days after our own report. A hold on
one domain does not stop the loader.** *Updated 20:10 UTC:* **nor the second stage. Two hours after its
check-in name on `adguardns.org` failed, it used the same name on `adguardns.com`, through Cloudflare,
and its check-in was answered.** [Update of 4 December](#update-4-december-2026).

*Update, 9 December 2026:* **the same as on 4 December. The same four server names still
point to Cloudflare, 17 days after they were first reported to Cloudflare; their three domains have no
hold. The other four still do not exist.** [Update of 9 December](#update-9-december-2026).

**Do not contact these servers yourself, and do not run anything taken from an infected router.**
You do not need to: everything below can be reported from this page and from your own router's
evidence.

## How you can help, in four steps

1. **Email each registrar** about its domains, using the [registrar template](#template-for-a-registrar).
   Three emails in all.
2. **File one Cloudflare report per hostname**, eight in all, using the
   [field-by-field guide](#cloudflares-form-field-by-field).
3. **If the backdoor was on your own router, say so** in every report: the date on its file
   `/bin/ulogd` and, if you decoded it, which server names it used. Send only your own router's details.
4. **Keep any reply** you get. If it says the domain or service was suspended, tell us through an issue
   on this repository and we will update the table below.

## What to report, and to whom

| Domain | Server names (hostnames) | Registrar | Registrar's abuse address |
|---|---|---|---|
| `adguardns.com` | `cdn.adguardns.com`, `up.adguardns.com` | NameCheap, Inc. | `abuse@namecheap.com` |
| `openwrt-project.org` | `cdn.openwrt-project.org` | NameCheap, Inc. | `abuse@namecheap.com` |
| `adguardns.org` | `cdn.adguardns.org`, `up.adguardns.org` | Name.com, Inc. | `abuse@name.com` |
| `adxinsight.com` | `cdn.adxinsight.com` | Name.com, Inc. | `abuse@name.com` |
| `adsanalypro.com` | `up.adsanalypro.com` | Name.com, Inc. | `abuse@name.com` |
| `lede-openproject.org` | `cdn.lede-openproject.org` | GoDaddy.com, LLC | `abuse@godaddy.com` |

- The registrars and their abuse addresses are from each domain's own registry record (RDAP), read on
  28 November 2026.
- **Cloudflare** stands in front of all six. It takes reports through its web form at
  <https://abuse.cloudflare.com>, not by email: its [reporting page](https://www.cloudflare.com/trust-hub/reporting-abuse/)
  says it is "generally unable to process complaints submitted to us by email".
- The registrar controls the domain; Cloudflare stands in front of the server behind it. Report to both.

**Credit.** The six domains were first mapped publicly by the forum user rdizzie: their registration
dates in [post 18](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/18)
(22 November), and in [post 50](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/50)
(24 November) three registration waves, each with its own registrars and its own pair of Cloudflare
name servers. We checked the registration dates and name servers in the registries' records ourselves.
rdizzie also set out why reporting all of them matters, in
[post 52](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/52):
spread over three registrars and separate Cloudflare accounts, the operator can keep control
"until ALL registrars, hosting providers, and Cloudflare turn everything off".

## Template for a registrar

One email per registrar, naming only that registrar's domains. Replace the parts in square brackets;
delete the bracketed paragraph about your own router if the backdoor was not on it.

To: `[the registrar's abuse address, from the table]`

Subject:
```
Malware command-and-control: [the domains] (backdoor on compromised GL.iNet routers)
```

Body:
```
Hello,

I am reporting [this domain / these domains], registered through [registrar], used as command-and-control servers for a backdoor installed on compromised GL.iNet routers:

- [domain] (server [hostname])

The backdoor was installed on GL.iNet routers from September 2025 to May 2026. It starts at every boot, reports the router's serial number, addresses, model and firmware to these servers, and downloads a second program that can run any command on the router and open a proxy into the network behind it. GL.iNet's security notice acknowledges it: https://www.gl-inet.com/blogs/blog/glinet-security-notice-2026-11-20

The server names are in the backdoor's own files, decoded here with file hashes:
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/older-backdoor-loader.md
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/older-backdoor-second-stage.md

Status on 28 November 2026, when all of these servers were still answering:
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/takedown.md

[I found this backdoor on my own GL.iNet [model] router. Its files are dated [date]. Its loader used [server names].]

I am asking you to:
1. Suspend [the domain(s)].
2. Preserve the registrant and account records for law enforcement and for GL.iNet's investigation.
3. Confirm receipt and tell me whether action was taken.

Regards,
[your name]
```

## Cloudflare's form, field by field

Go to <https://abuse.cloudflare.com> and choose the category **Phishing & Malware**. The form takes
**one hostname per report**: all the URLs in one report must share a hostname, so the eight hostnames
need eight reports. The field names below are the form's own, as it showed them on 28 November 2026.

| Field | What to enter |
|---|---|
| Your full name, Your email address, Confirm email address | Yours. Required |
| Title, Company name, Telephone | Optional |
| **Evidence URLs** | The URLs for **one** hostname, from the table below. The form refuses URLs on more than one hostname |
| **Logs or other evidence of abuse** | The evidence text below, with the hostname filled in. The form says this field "may be released by Cloudflare to third parties such as the Lumen Database": put nothing in it that you would not publish |
| Targeted Brand | Leave empty. These are not phishing pages; the names imitate AdGuard and OpenWrt, but nothing we have links them to those projects |
| Reporter current country | Optional |
| User agent | Optional. Leave empty unless you saw the servers yourself, which you should not need to |
| Comments | Optional. The form says comments are kept inside Cloudflare, except for reports it delegates to the site's owner. A line saying this is one of eight reports for the same operator helps Cloudflare link them |
| Please forward my report to the website hosting provider | Yes. The host is the one that can switch the server off |
| Include my name and contact information ... to the website hosting provider | Your choice. It lets the host ask you for evidence |
| Please forward my report to the website owner | In our reports this box could not be unchecked |
| Include my name and contact information ... to the website owner | **No.** The website owner here is the operator of the backdoor |
| DSA certification of bona fide belief | Tick it if you believe the report is accurate. The form says Cloudflare may require it before acting, where the site uses Cloudflare's hosting services |
| Verify you are human, Submit | Yours to do |

**The eight hostnames, and what to put in Evidence URLs for each:**

| Report | Hostname | Evidence URLs | What the backdoor uses it for |
|---|---|---|---|
| 1 | `cdn.adguardns.com` | `https://cdn.adguardns.com/v1/gl/access` and `https://cdn.adguardns.com/v1/gl/download` | loader: reports the router, downloads the second stage |
| 2 | `up.adguardns.com` | `https://up.adguardns.com/v1/gl/instance` | second stage: checks in for orders |
| 3 | `cdn.adguardns.org` | `https://cdn.adguardns.org/v1/gl/access` and `https://cdn.adguardns.org/v1/gl/download` | loader |
| 4 | `up.adguardns.org` | `https://up.adguardns.org/v1/gl/instance` | second stage |
| 5 | `cdn.lede-openproject.org` | `https://cdn.lede-openproject.org/v1/gl/access` and `https://cdn.lede-openproject.org/v1/gl/download` | loader |
| 6 | `cdn.adxinsight.com` | `https://cdn.adxinsight.com/v1/gl/access` and `https://cdn.adxinsight.com/v1/gl/download` | loader |
| 7 | `cdn.openwrt-project.org` | `https://cdn.openwrt-project.org/v1/gl/access` and `https://cdn.openwrt-project.org/v1/gl/download` | loader |
| 8 | `up.adsanalypro.com` | `https://up.adsanalypro.com/v1/gl/instance` | second stage |

**Evidence text** (replace `[hostname]` and the role sentence; delete the last bracketed paragraph if the
backdoor was not on your router):

```
[hostname] is a command-and-control server of a backdoor installed on compromised GL.iNet routers from September 2025 to May 2026. The same operator uses eight hostnames on six domains behind Cloudflare: cdn.adguardns.com, up.adguardns.com, cdn.adguardns.org, up.adguardns.org, cdn.lede-openproject.org, cdn.adxinsight.com, cdn.openwrt-project.org and up.adsanalypro.com. I am filing one report per hostname, as this form requires.

[For a cdn. hostname:] The backdoor's loader reports each router's serial number, addresses, model and firmware to this hostname (/v1/gl/access) and downloads a second-stage program from it (/v1/gl/download).
[For an up. hostname:] The backdoor's second stage, a program that can run any command on the router and open a proxy into the network behind it, checks in with this hostname (/v1/gl/instance).

The hostname is in the backdoor's own files. Decoding and file hashes:
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/older-backdoor-loader.md
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/older-backdoor-second-stage.md
Status on 28 November 2026, when this hostname was still answering:
https://github.com/RemoteToHome-io/gl-security-incident-2026/blob/main/docs/takedown.md

Please stop serving this hostname, forward this report to the hosting provider of the server behind it, and preserve the account records for law enforcement and for GL.iNet's investigation. GL.iNet's security notice: https://www.gl-inet.com/blogs/blog/glinet-security-notice-2026-11-20

[I found this backdoor on my own GL.iNet router. Its files are dated [date].]
```

## Status on 28 November 2026

**The older backdoor (installed from September 2025 to May 2026).** Its loader and second stage use
eight server names on six domains ([loader](older-backdoor-loader.md),
[second stage](older-backdoor-second-stage.md)).

| Domain | Registry status, 17:57 UTC | Answering, 18:07 to 18:14 UTC |
|---|---|---|
| `adguardns.com` | registered, no hold, Cloudflare name servers | yes |
| `adguardns.org` | registered, no hold, Cloudflare name servers | yes |
| `adxinsight.com` | registered, no hold, Cloudflare name servers | yes |
| `adsanalypro.com` | registered, no hold, Cloudflare name servers | yes |
| `lede-openproject.org` | registered, no hold, Cloudflare name servers | yes |
| `openwrt-project.org` | registered, no hold, Cloudflare name servers | yes |

- **Registry status** is the registries' own RDAP record. All six are registered until dates between
  July 2027 and August 2028.
- **"Answering"** means: each of the eight names resolved to Cloudflare's addresses, accepted a
  connection, and answered our requests with pages from an nginx web server. On the backdoor's own
  paths (`/v1/gl/access`, `/v1/gl/download`, `/v1/gl/instance`) it answered a plain request with
  `404`. The backdoor itself sends POST requests, which we did not send, so this does not show whether
  it would still hand out its program. It shows that the servers are up.
- The servers gave two versions of the nginx web server: one on `adguardns.com` and `adguardns.org`,
  another on the other four domains. That split follows the two builds of the backdoor we found on
  routers (42 routers and 7). It shows two versions, not how many machines.

**The attack of November 2026.**

| Target | Status, 28 November 2026 |
|---|---|
| `170.39.226.219`, the remote shells' server | no connection on any of the five ports the shells used; the provider says it suspended the server on 21 November ([attacker infrastructure](attacker-infrastructure.md#abuse-report); *reworded 3 December 2026: this read as our own finding*) |
| `66.245.219.252`, the KVM implant's report server | no connection on port 8899 or 8000 |
| `65.20.71.131` (reported by others) | no connection on port 5912 or 8000 |
| `gl-inet.top`, the KVM implant's look-alike name | **suspended at the registry** ("server hold" in its RDAP record at 17:57 UTC, which it did not have on 24 November); it no longer resolves |

"No connection" means our connection attempts timed out. That fits a server that is down, an address
that is no longer routed, or a firewall that drops our traffic; from one place we cannot tell these
apart.

**How we checked.** On 28 November, from a VPN exit, as a single authorised check: a DNS lookup of each
name, a connection to the listed ports, a TLS handshake, and plain HTTP `HEAD` and `GET` requests with
nothing sent in them. Nothing in the backdoor's own protocol was sent, and nothing was downloaded. Every
command and answer is recorded.

*Added 29 November 2026:* this describes the 28 November check only. On 29 November a separate lab
test sent the backdoor's own protocol and downloaded its second stage
([below](#still-serving-malware-on-29-november)).

## What we have sent

| Date | To | What | Answer |
|---|---|---|---|
| 21 November 2026 | the hosting provider of `170.39.226.219` | abuse report | the provider replied the same day that it had suspended the server; not checked by us ([attacker infrastructure](attacker-infrastructure.md#abuse-report)) |
| 22 November 2026 | Cloudflare | *Not ours (Reported):* GL.iNet told us all six domains, the eight hostnames and three addresses had already been reported to Cloudflare on 22 November, with no response by 28 November. We have not seen those reports | none by 28 November, as GL.iNet told it |
| 28 November 2026 | NameCheap (`abuse@namecheap.com`) | `adguardns.com`, `openwrt-project.org` | none yet |
| 28 November 2026 | Name.com (`abuse@name.com`) | `adguardns.org`, `adxinsight.com`, `adsanalypro.com` | none yet |
| 28 November 2026 | GoDaddy (`abuse@godaddy.com`) | `lede-openproject.org` | none yet |
| 28 November 2026 | Cloudflare (web form) | eight reports, one per hostname | none yet. *Updated 2 December 2026:* answered on 2 December between 18:11 and 18:38 UTC; six answers say the reported URLs are "no longer accessible" or "no longer visible", two only acknowledge the report. See [the update of 2 December](#update-2-december-2026) |

## Update, 29 November 2026

**In short:** on 29 November all eight server names still resolved, and none of the six domains had
a hold at its registry. GoDaddy told another reporter on 23 November that it had taken "appropriate
action" on `lede-openproject.org`. That domain still has no hold at its registry, and its server
name still resolves. `gl-inet.top` stays suspended.

### Still serving malware on 29 November

On 29 November, at 14:57 and 15:01 UTC, `cdn.adguardns.com` answered a check-in with a download
instruction. At 15:01 it served the second-stage program, build A. We sent the check-in from a lab
router on an isolated network
([method](older-backdoor-loader.md#13-observed-live-29-november-2026)). If you report these
servers, you can say so.

### Our check, 29 November 2026, finished 05:27 UTC

| Domain | Registry status (RDAP) | Server names resolve (DNS, through 1.1.1.1) |
|---|---|---|
| `adguardns.com` | registered, no hold | `cdn.`, `up.`: yes, Cloudflare addresses |
| `adguardns.org` | registered, no hold | `cdn.`, `up.`: yes, Cloudflare addresses |
| `adxinsight.com` | registered, no hold | `cdn.`: yes, Cloudflare addresses |
| `adsanalypro.com` | registered, no hold | `up.`: yes, Cloudflare addresses |
| `lede-openproject.org` | registered, no hold; four statuses beginning "client" (delete, renew, transfer and update prohibited) | `cdn.`: yes, Cloudflare addresses |
| `openwrt-project.org` | registered, no hold | `cdn.`: yes, Cloudflare addresses |
| `gl-inet.top` | **server hold** | no (NXDOMAIN) |

- This check is DNS and the registries' own records (RDAP) only. It made no connection to the
  servers, so it does not say whether they answer. On 28 November they did (above).
- All twelve addresses the eight names resolved to are in Cloudflare's published ranges
  (<https://www.cloudflare.com/ips-v4>, read on 29 November).
- ICANN's [page on these status codes](https://www.icann.org/resources/pages/epp-status-codes-2014-06-16-en)
  says "Client status codes are set by registrars". None of the four on `lede-openproject.org` is a
  hold, and the name still resolves. The record does not show whether any of them was set as an
  action on a report.

### Reports sent by others (Reported)

A community member set out the reports they sent, and the answers, in
[a public reply to our Reddit post](https://www.reddit.com/r/GlInet/comments/1y7uwu8/comment/19tc17ofkszog/).
We list them as given; we have not seen the reports or the answers.

| Domain or address | Reported to, and when | Answer, as they give it |
|---|---|---|
| `adguardns.com` | Cloudflare, NameCheap, 22 Nov; AdGuard told of the look-alike name | none |
| `adguardns.org` | Cloudflare, Name.com, PIR.org, 22 Nov; AdGuard told | PIR: report numbers given, status "triaged" on 23 Nov, nothing since; others none |
| `adxinsight.com` | Cloudflare, Name.com, 22 Nov | none |
| `lede-openproject.org` | Cloudflare, GoDaddy, PIR.org, 22 Nov; the Software Freedom Conservancy told (they describe it as the OpenWrt project's steward) | GoDaddy, 23 Nov: "Your claim has been reviewed and resolved. Appropriate action has been taken."; PIR: "triaged" 23 Nov; Cloudflare none |
| `openwrt-project.org` | Cloudflare, NameCheap, PIR.org, 22 Nov; the Software Freedom Conservancy told | PIR: "triaged" 23 Nov; others none |
| `adsanalypro.com` | Cloudflare, Name.com, 23 Nov | none ("No response from Cloudflare or NameCheap", as written; the report went to Name.com) |
| `gl-inet.top` | NameSilo (registrar), NIC.top, 22 Nov | NameSilo, 22 Nov: it is "solely the registrar" and would not act; NIC.top, 26 Nov: it applied "serverHold" |
| `66.245.219.252`, `65.20.71.131` | The Constant Company, Vultr, Choopa, 22 Nov | none |

- What fits our own records: `gl-inet.top` had no hold on 24 November and had one on 28 November,
  which fits NIC.top's answer of 26 November. Whatever GoDaddy did, `lede-openproject.org` still
  has no hold, and its server name still resolves (our check above).

## Update, 30 November 2026

### Still serving malware on 30 November, on both groups of names

On 30 November a lab router of ours, carrying the identity of an infected router we cleaned, ran the
older backdoor and was given the second stage again and again
([method and every exchange](older-backdoor-loader.md#14-observed-live-30-november-2026)):

- All five loader names answered a beacon with a download instruction: `cdn.adguardns.com`,
  `cdn.adguardns.org`, `cdn.lede-openproject.org`, `cdn.adxinsight.com` and `cdn.openwrt-project.org`.
- `cdn.adguardns.com` served four second-stage programs, one per CPU type; the three older names
  served an older one.
- Both check-in back ends we called answered: `up.adguardns.com` and `up.adsanalypro.com`.
- Cloudflare had renewed the two `adguardns` certificates on 27 and 28 November.

If you report these servers, you can say all of this.
[What the servers are](attacker-infrastructure.md#what-the-servers-are-seen-through-their-own-protocol-30-november-2026).

## Update, 2 December 2026

### Cloudflare's answers do not show the servers are down

Cloudflare answered our eight reports on 2 December 2026, between 18:11 and 18:38 UTC:

| Report | Hostname | Cloudflare's answer |
|---|---|---|
| 1 | `cdn.adguardns.com` | "The URLs included in your report are no longer accessible" |
| 2 | `up.adguardns.com` | "The reported content is no longer visible at the URLs included in your complaint" |
| 3 | `cdn.adguardns.org` | no longer accessible (same wording as report 1) |
| 4 | `up.adguardns.org` | no longer accessible |
| 5 | `cdn.lede-openproject.org` | an acknowledgement only |
| 6 | `cdn.adxinsight.com` | no longer accessible |
| 7 | `cdn.openwrt-project.org` | an acknowledgement only |
| 8 | `up.adsanalypro.com` | no longer accessible |

These answers are about the URLs, not the servers. The program behind these names answers a plain
request for any of its three paths with HTTP 404 and the text `404 page not found`; the backdoor
uses a different kind of request (POST), and it is to that request that the servers answered with
tasks and malware on 30 November (above, and
[what the servers are](attacker-infrastructure.md#what-the-servers-are-seen-through-their-own-protocol-30-november-2026)).
So a check that loads the reported URLs sees "not found" whether or not the servers are up
[inference: Cloudflare's answers do not say how it checked]. None of the answers says that
Cloudflare stopped serving a hostname.

We have not checked the servers since 1 December. If you report them, say that a plain request gets
a 404 by design and that the backdoor's own requests were answered on 30 November.

## Update, 3 December 2026

### Three domains on hold, three still up behind Cloudflare

Read on 3 December 2026 between 04:44 and 04:45 UTC: the registries' own records (RDAP) for the six
domains, and the eight server names in public DNS (Cloudflare's and Google's resolvers). We did not
contact any of the servers.

| Domain | Server names | Registrar | Registry status | Server names in DNS |
|---|---|---|---|---|
| `adguardns.org` | `cdn.`, `up.` | Name.com | **client hold** | do not exist (NXDOMAIN) |
| `adxinsight.com` | `cdn.` | Name.com | **client hold** | does not exist (NXDOMAIN) |
| `adsanalypro.com` | `up.` | Name.com | **client hold** | does not exist (NXDOMAIN) |
| `adguardns.com` | `cdn.`, `up.` | NameCheap | no hold | point to Cloudflare |
| `openwrt-project.org` | `cdn.` | NameCheap | no hold | points to Cloudflare |
| `lede-openproject.org` | `cdn.` | GoDaddy | no hold | points to Cloudflare |

- **Name.com has acted on all three of its domains.** Its records for all three were last changed on
  1 December 2026 between 05:02:35 and 05:02:36 UTC. A record's "last changed" time is not proof of
  when a hold was set, so we say only that the holds are in place now. We reported these domains to
  Name.com on 28 November, and others did on 22 and 23 November (above).
- **NameCheap and GoDaddy have not.** We reported `adguardns.com` and `openwrt-project.org` to NameCheap,
  and `lede-openproject.org` to GoDaddy, on 28 November; others reported them to both on 22 November
  (above).
- **Four server names are still behind Cloudflare:** `cdn.adguardns.com`, `up.adguardns.com`,
  `cdn.lede-openproject.org` and `cdn.openwrt-project.org`. They were first reported to Cloudflare on
  22 November (by others, Reported above) and by us on 28 November: 11 and 5 days before this check.
  The malware was last delivered through Cloudflare's network in our test of 30 November, 8 days
  after the first report. Whether it is still delivered today we have not checked: that needs a
  test against the servers, which we have not run since 1 December.
- With `adguardns.org` held, the backdoor's first group loses one of its two pairs of names; the
  other pair, on `adguardns.com`, still resolves. The second group keeps two of its three download
  names (`cdn.lede-openproject.org`, `cdn.openwrt-project.org`) and has lost its only check-in name,
  `up.adsanalypro.com`.

## Update, 4 December 2026

### The loader moves to the domain that is not held, and still gets its malware through Cloudflare

Our test router runs the older backdoor's loader, as in our test of 30 November (above). On
4 December 2026 it ran by itself, about six minutes after the router was switched on. Read from the
capture on the router's own network segment:

| Time (UTC) | What the router did | Answer |
|---|---|---|
| 18:06:06 | asked DNS for `cdn.adguardns.org` | does not exist (NXDOMAIN) |
| 18:06:11 | asked DNS for `cdn.adguardns.com` | 2 addresses, both Cloudflare's |
| 18:06:11 to 18:06:12 | HTTPS to one of them | about 3.5 kB came back |
| 18:06:12 to 18:06:16 | HTTPS to the other | about 3 MB came back |
| 18:06:17 | the second stage asked DNS for `up.adguardns.org` | does not exist (NXDOMAIN) |

Both addresses fall in the ranges Cloudflare publishes as its own
([cloudflare.com/ips-v4](https://www.cloudflare.com/ips-v4), read 4 December 18:35 UTC).

What this shows:

- **Holding one domain does not stop the loader.** When the `.org` name did not exist, it tried the
  same name on `.com` five seconds later and carried on.
- **Cloudflare still carries the malware.** The download came through Cloudflare's network on
  4 December, 12 days after the names were first reported to Cloudflare (22 November, by others;
  Reported above) and 6 days after our own report (28 November). This answers the open question in
  the update of 3 December.
- **The hold did stop one step.** After the download, the second stage asked only for
  `up.adguardns.org` and got no address. When we read the router at 18:32 UTC it was still running,
  with no network connection open. Whether it later tries again, or tries the `.com` name, we have
  not yet seen.

  *Updated 4 December 2026, 20:10 UTC:* it tried again, and the hold only delayed it. At 20:06:17 UTC,
  7,200 seconds after the failed lookup, the second stage asked DNS for `up.adguardns.com` and got two
  addresses, both Cloudflare's. At 20:06:18 it connected over HTTPS to one of them and the server
  answered its check-in. So a hold on one domain delays the second stage by two hours; it does not stop
  it while the other domain still resolves. One observation, on one test router.

Read again on 4 December between 18:44 and 18:45 UTC, the same way as on 3 December: `adguardns.org`
is still on client hold; `adguardns.com`, `openwrt-project.org` and `lede-openproject.org` still have
no hold; and the four server names on them, `cdn.adguardns.com`, `up.adguardns.com`,
`cdn.lede-openproject.org` and `cdn.openwrt-project.org`, still point to Cloudflare addresses
(Cloudflare's and Google's resolvers).
We did not re-read the registry records of `adxinsight.com` and `adsanalypro.com`; their server
names still do not exist.

If you report these names, you can add that on 4 December the backdoor's own request through
Cloudflare was answered with its malware.

## Update, 9 December 2026

### Four names still behind Cloudflare, four still held

Read on 9 December 2026: the registries' own records (RDAP) between 03:05:24 and 03:05:26 UTC, and the
eight server names in public DNS (Cloudflare's and Google's resolvers) at 03:05 UTC; at 07:32 UTC each name
still resolved, or still did not, as at 03:05. We did not contact any of the servers.

| Domain | Server names | Registrar | Registry status | Server names in DNS |
|---|---|---|---|---|
| `adguardns.com` | `cdn.`, `up.` | NameCheap | no hold | point to Cloudflare |
| `openwrt-project.org` | `cdn.` | NameCheap | no hold | points to Cloudflare |
| `lede-openproject.org` | `cdn.` | GoDaddy | no hold | points to Cloudflare |
| `adguardns.org` | `cdn.`, `up.` | Name.com | **client hold** | do not exist (NXDOMAIN) |
| `adxinsight.com` | `cdn.` | Name.com | **client hold** | does not exist (NXDOMAIN) |
| `adsanalypro.com` | `up.` | Name.com | **client hold** | does not exist (NXDOMAIN) |

- The addresses returned for the four names that resolve are all in the ranges Cloudflare publishes as
  its own ([cloudflare.com/ips-v4](https://www.cloudflare.com/ips-v4), read 9 December 03:05 UTC).
- The names were first reported to Cloudflare on 22 November (by others; Reported above) and by us on
  28 November: 17 and 11 days before this check.
- This check shows only that the names still resolve. The last server answer to the backdoor that this
  page records is that of 4 December (above). We have not tested the servers since.

## Limits

- One check, from one place, at one time. A server can come back, move, or answer others differently.
- We did not send the backdoor's own requests, so we do not know what its servers would hand a router
  today. *Added 30 November 2026:* this is about the check of 28 November; on 29 and 30 November
  we did, from a lab router (the updates above).
- The registrars' and Cloudflare's processes are theirs; we do not know how they weigh a report.
