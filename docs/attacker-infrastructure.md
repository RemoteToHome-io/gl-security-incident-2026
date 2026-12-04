# The address the remote shells connected to

What is publicly known about `170.39.226.219`, the address in findings R-1 and R-2. Everything here
comes from public registries and public databases, looked up on 21 November 2026, and one outside
reachability test on 22 November. We did not connect to the address ourselves. Times are UTC.

*Added 4 December 2026:* GL.iNet now says that the connections from devices to `170.39.226.219`
between 20 November 19:13 UTC and 21 November 12:57 UTC, the reverse shells included, were its own
investigation and remediation. This page was written before that statement and is left as written,
with "attacker" where we wrote it. What the statement
covers in our records, and what it does not: [GL.iNet's timeline of 4 December](gl-statements.md#glinets-timeline-4-december-2026).

## What it is

| Item | Value | Source |
|---|---|---|
| Address | `170.39.226.219`, TCP, a different port for each affected router (41221, 41297, 42499, 43104 and 43149 among those seen) | Findings R-1, R-2, R-13 |
| Reverse DNS | `aa27e2db.ewr.customer.misaka.io` | DNS lookup |
| Network | `170.39.226.0/24`, registry name US-MISAKA-EWR02-1, inside `170.39.224.0/22` (MISAKA-ARIN-02) | ARIN registration data |
| Registered to | Misaka Network, Inc. | ARIN registration data |
| Addresses in the record | The registrant's address is in Dover, Delaware. The range's own remark gives 275 Hartz Way, Secaucus, New Jersey | ARIN registration data, read again 24 November 2026 |
| Customer named in the registry | None. No reassignment to a customer is recorded. | ARIN registration data |
| Routed by | AS917 (AS57695 until late 2024) | RIPEstat routing data |
| Earlier use | One passive-DNS record: `szlsntvpnxxx04.top` pointed here for about 13 hours on 22 January 2022 | AlienVault OTX |
| Reputation databases | No record in GreyNoise or Shodan InternetDB | Those services' public lookups |

## What that does and does not tell us

- The reverse DNS name follows the hosting provider's naming for customer servers, and other
  addresses in the same range have names of the same form. This looks like a server rented from the
  provider. It does not mean the provider is involved.
- The registry does not say who rented it. Only the provider knows that.
- *Added 24 November 2026.* Where it is: `EWR` in the range's name and in the DNS name is the
  airport code for Newark, and the record's remark gives an address in Secaucus, New Jersey. So
  the registry places this range at the provider's site in northern New Jersey, in the United
  States. That is what the provider recorded. We did not check the machine's location by any other
  means, and where a server is rented says nothing about where the person renting it is.
- "No record" in a reputation database means nobody had reported the address there. It is not a
  clean bill of health.
- The 2022 domain no longer resolves and may belong to an earlier user of the address.
- Not checked: AbuseIPDB, abuse.ch, Censys and VirusTotal, which need a login or blocked automated
  lookups.

## Abuse report

We sent an abuse report to the provider's published abuse contact on **21 November 2026 at 17:24
UTC**, copied to the provider's network operations contact and to GL.iNet. It gives the three known
connections with their ports and times, and asks the provider to stop the service on that address
and to preserve the server and its records for 19 to 22 November 2026.

**The provider replied on 21 November 2026 at about 20:54 UTC** (Provider statement):

- it has suspended the server and notified its customer;
- the data has been preserved under its standard abuse process;
- it has no network flow records for that site;
- it will give further details only on a subpoena or similar legal request.

On 22 November at 07:21 UTC we asked a public test service to try the address from 20 points
around the world: ping, and TCP to three ports including two the attack used. None got an
answer; every attempt timed out or was rejected as unreachable. That agrees with the provider's
statement. It does not show since when.

So the known address should no longer accept these connections, and the evidence on it is held
for an investigation by GL.iNet or law enforcement. A shell that is still running on a router
keeps trying to reconnect until it is stopped or the router restarts, and the attacker may use
another address.

If your device connected to this address, you can report it too. The provider's abuse contact, as
published in the ARIN registry, is `abuse-arin@misaka.email` (email only). Include your connection's
port, the time it started in UTC, and your public IP address at the time so the provider can match
it in its own records.

## Blocking it

Dropping traffic to `170.39.226.0/24` is a reasonable stopgap, shown in the
[README](../README.md#reducing-exposure-until-fixed-firmware-is-installed). It only covers the
address the router shells used.

## Other addresses, reported

Two more addresses are reported for the KVM side of the attack: `66.245.219.252` and
`65.20.71.131`, from the network logs of a compromised GL-RM1 and from the installer script it
downloaded on 19 November ([BleepingComputer, 22 November 2026](https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/)). *Corrected 23 November 2026:* this page said we had not seen either on a router. We have now
found the first of them in the saved memory of one router's cloud client, inside a command sent
through GL.iNet's cloud: `http://66.245.219.252:8899/wake?m=KK_<id>` (finding A-6). Forum users
report the KVM implant calls the same server, port and path. The second address,
`65.20.71.131`, is in none of the 255 memory images we hold.

*Added 24 November 2026.* Where these two are registered, looked up by us in the public
registration databases on 24 November 2026:

| Address | Range | Registered to | Place given in the record |
|---|---|---|---|
| `66.245.219.252` | `66.245.216.0/21`, in the RIPE database, registered 23 June 2026 | maintained by `MAINT-AS20473` | country code **JP** (Japan) |
| `65.20.71.131` | `65.20.64.0/19`, in the ARIN database, range name `VULTR`, registered 15 April 2022 | Vultr Holdings LLC; parent The Constant Company, LLC, of West Palm Beach, Florida | the Vultr entry's address is in **Mumbai, India** |

- Both are ranges of the hosting company Vultr (network AS20473), as forum researchers reported.
  That part is now **Verified** by us from the registries.
- The records place the two ranges in Japan and in India, not in the United States. As above, that
  is what the registry holds. We did not check the machines' locations by any other means, and
  neither record names a customer.
- Three servers, then, at two hosting companies, in ranges recorded in three countries. All three
  are ordinary rentals as far as the records show.

## Servers of the older backdoor

Separate from the above. Read from our own samples on 23 November 2026 (findings R-28 to R-30):

| Name | Used by | Path |
|---|---|---|
| `cdn.adguardns.com`, `cdn.adguardns.org` | the loader, 33,722-byte build (42 of 49 routers) | `/v1/gl/access`, downloads from `/v1/gl/download` |
| `cdn.lede-openproject.org`, `cdn.adxinsight.com`, `cdn.openwrt-project.org` | the loader, 35,745-byte build (7 of 49) | the same |
| `up.adguardns.com`, `up.adguardns.org` | the second stage, build on 42 routers | `/v1/gl/instance` |
| `up.adsanalypro.com` | the second stage, build on 7 routers | `/v1/gl/instance` |

All are reached over HTTPS. The names imitate AdGuard, OpenWrt and an advertising service; nothing
we have links them to those. If your DNS resolver keeps a query log, look for these names: a device that
asks for one of them should be checked at once. Blocking them stops the loader from fetching the
second stage; it does not remove anything.

*Added 28 November 2026:* on 28 November between 18:07 and 18:14 UTC all eight names still resolved
and still answered our requests, and all six domains were still registered with no
hold. `gl-inet.top`, the KVM implant's look-alike name below, is now suspended at its registry. Who
to report each domain to, with templates: [docs/takedown.md](takedown.md).

*Added 24 November 2026.* Registration of these names, and of the KVM implant's look-alike name,
looked up by us in the registries' own records on 24 November 2026 (times UTC):

| Name | Registrar | Registered | Name servers |
|---|---|---|---|
| `lede-openproject.org` | GoDaddy | 4 July 2025 07:25:38 | Cloudflare (duke, ivy) |
| `adxinsight.com` | Name.com | 4 July 2025 07:33:36 | Cloudflare (duke, ivy) |
| `adsanalypro.com` | Name.com | 4 July 2025 07:33:39 | Cloudflare (duke, ivy) |
| `openwrt-project.org` | NameCheap | 18 August 2025 15:15:06 | Cloudflare (ivan, natasha) |
| `adguardns.com` | NameCheap | 8 December 2025 07:44:27 | Cloudflare (sreeni, thaddeus) |
| `adguardns.org` | Name.com | 8 December 2025 08:09:17 | Cloudflare (sreeni, thaddeus) |
| `gl-inet.top` (KVM implant) | NameSilo | 16 November 2026 07:02:10 | dnsowl.com |

- **`adsanalypro.com` was registered three seconds after `adxinsight.com`, at the same registrar,**
  and uses the same pair of name servers as it and as `lede-openproject.org`. We found
  `up.adsanalypro.com` only in our own samples. The record shows the same registrar, three
  seconds apart and the same name servers. It names no registrant, so it does not show who
  registered either name; what the timing suggests is under inference 4 on the
  [inferences page](inferences.md). *Corrected 25 November 2026: this said the record "ties it to
  the same hands as the names forum users had already found".*
- The dates agree with what forum users reported: three names on 4 July 2025 within eight minutes,
  one on 18 August 2025, two on 8 December 2025 within 25 minutes, and `gl-inet.top` four days
  before the attack of 20 November. (*Note, 25 November 2026:* when this was written forum users had reported two
  of the 4 July names: acs in [post 2](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/2)
  on 21 November, and rdizzie with the times in [post 18](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/18)
  on 22 November. The third, `adsanalypro.com`, is in rdizzie's later account,
  [post 50](https://forum.gl-inet.com/t/found-other-malware-while-looking-for-11-20-evidence/73097/50)
  of 24 November, written after we published the name. From first to last the three
  registrations run from 07:25:38 to 07:33:39, a second over eight minutes.)
- Every older-backdoor name sits behind Cloudflare's name servers, in three pairs. `gl-inet.top`
  uses its registrar's own. The records name no owner for any of them.
- **A pair of name servers is not an account.** *Added 25 November 2026.* Forum posts 18 and
  50 (linked above) read the three pairs as three separate Cloudflare accounts. The pairs do not
  show that. Cloudflare's documentation says it favours the same name-server names for all zones
  in an account, and also that zones in the same account can be given different names when
  there is a conflict
  ([Cloudflare, nameserver options](https://developers.cloudflare.com/dns/nameservers/nameserver-options/),
  read 25 November 2026). So three pairs fit three accounts and also fit one. That page does not
  say whether two different accounts can be given the same pair, so we do not read a shared pair
  as proof of one account either.
- **When the records were last changed** (the same lookups, 24 November 2026): `adxinsight.com`
  and `adsanalypro.com` on 27 June 2026 at 03:22:34 and 03:22:35 UTC; `lede-openproject.org`,
  `openwrt-project.org` and `adguardns.org` on 12 August 2026 at 01:10:51, 03:47:46 and 08:30:51
  UTC; `adguardns.com` on 8 December 2025, its registration day. The records give a time, not
  what was changed. Two of the names now expire in 2028 and four in 2027. The two changed on
  27 June are `.com` names at one registrar; the three changed on 12 August are the three `.org`
  names, at three registrars. Forum post 50 reads these changes as renewals; the records we saved
  do not say.
- **Certificates** (public certificate-transparency records, looked up 24 November 2026):
  - On 19 August 2025, the morning after `openwrt-project.org` was registered, certificates for
    `adxinsight.com`, `openwrt-project.org` and `lede-openproject.org` start between 05:50:31 and
    06:01:11 UTC, as forum users reported. `adsanalypro.com` follows in the same run, at 06:03:37
    and 06:05:27. That is a second record tying it to the others.
  - `adxinsight.com` and `adsanalypro.com` each also have a certificate from the same authority
    dated 5 July 2025, the day after the two were registered three seconds apart.
  - Two names had earlier owners. `adguardns.com` has certificates from 2019 and 2020, and
    `openwrt-project.org` from 2021, years before they were registered again in 2025.
  - No certificate is recorded for `gl-inet.top`. The KVM implant reaches it over plain HTTP.
  - The times are each certificate's validity start, which an authority may set a little before
    the moment of issue.
- We read registration and certificate records only. We did not look the names up in DNS and did
  not contact any of the servers.

### What the servers are, seen through their own protocol (30 November 2026)

*Added 30 November 2026.* From the lab run on the [loader page, section 14](older-backdoor-loader.md#14-observed-live-30-november-2026):
the backdoor's own requests, and requests of ours from a lab router carrying a cleaned router's
identity: to the same three paths, their parent folders `/v1/gl/` and `/v1/`, and `/v1/gl` and
`/v1/gl/access/` (with and without a final slash). Nothing else. `/` was read in our check of
28 November.

**Two groups of names.** Group 1: `adguardns.com` and `adguardns.org`. Group 2:
`lede-openproject.org`, `adxinsight.com`, `openwrt-project.org` and `adsanalypro.com`. The loader
and the second stage's names are in the table above. On 30 November every loader name answered a
beacon with a task, and both check-in back ends we called answered.

**Cloudflare in front.** Every reply carried Cloudflare's headers, and the certificate was
Cloudflare's. The handshake that answered the second stage's check-ins was TLS 1.3 with
`TLS_AES_128_GCM_SHA256`, server fingerprint (JA3S) `eb1d94daa7e0344597e756a1fb6e7054`, the same
three times; the loader's connections were answered with other values. Cloudflare renewed the two `adguardns` certificates on 27 and
28 November 2026. The server behind Cloudflare, its address and its own certificate are not
visible from outside.

**What answers behind Cloudflare.**

| What we saw | Where |
|---|---|
| On group 1, `/v1/`, `/v1/gl/`, `/v1/gl` and `/v1/gl/access/` (30 November) and `/` (28 November) return nginx's own error page with its version, nginx/1.29.0. On group 2 only `/` was read, on 28 November: nginx/1.31.1 | nginx passes on exactly three paths: `/v1/gl/access`, `/v1/gl/download` and `/v1/gl/instance` |
| On those three paths a wrong method gets HTTP 404 with the 18-byte text `404 page not found` as `text/plain` | the program behind nginx |
| Every refusal by that program is a bare HTTP 400 with no text: a bad beacon, an unknown identifier, a bad or used token, an empty or broken check-in | the program behind nginx |
| The download answers a `Range` request with 206, and `If-Modified-Since` with 304, also for a date a year later than the file | the download |
| A beacon of 1,100,000 bytes got 400 from the program, not 413 from nginx | nginx's default 1 MB limit has been raised |
| Replies carry only Cloudflare's headers and `Content-Type`, `Content-Length`, and for the file `Accept-Ranges` and `last-modified`; no cookie, no header that names the program | all three paths |

What this suggests about the program is on the [inferences page](inferences.md), inference 6.

**Where the server is: not found.** Cloudflare reports its own time to fetch each reply from the
server behind it. It stayed near 300 ms (262 to 357 ms) over every check-in we sent, in bursts
and after pauses. That mixes distance with the server's own work, so it does not place the
server. The Cloudflare sites that answered us were the ones near our lab server, which says
nothing about the operator's.

*Added 1 December 2026:* the same figure, by kind of answer, over 25 readings on 30 November and
1 December (Cloudflare's `Server-Timing` header, `cfOrigin`, on the check-in path of the two
`adguardns` names; the header is absent from beacon and download answers and from
`up.adsanalypro.com`):

| Answer | Readings | Cloudflare's fetch from the server (`cfOrigin`) |
|---|---|---|
| A first check-in, which the server registers (48 bytes) | 21 | 271 to 357 ms, median 295 |
| A later check-in it only looks up (15 bytes) | 3 | 203, 205 and 262 ms |
| A refusal (HTTP 400) | 1 | 249 ms |

A registration costs about 80 to 90 ms more than a look-up, which is the server's own work
[inference]. The lowest figure, 203 ms, is the most that the network between Cloudflare and the
server can account for [inference]. It still does not place the server: the header does not say which
Cloudflare site made the fetch, or whether Cloudflare reused a connection or opened a new one, and
those change what 203 ms means. Within bursts of five requests 2 seconds apart, and after pauses of
60 and 300 seconds, the figures stayed level.

**The two groups behave as two records.** Group 2's loader names serve an older `ujaild` file
(2,871,712 bytes, last modified 7 November 2025; group 1's is from 9 December 2025). Group 2's
check-in back end, `up.adsanalypro.com`, gave the same identity a different instance number and a
24-hour wait where group 1 gives 12 hours. Whether that is a second server or one server keeping
two groups apart is not shown.

**Certificates, read again on 30 November 2026** (certificate-transparency records):
- Three group-2 domains also have certificates from 18 August 2025, the day before those listed
  above: `lede-openproject.org` at 13:25, `adxinsight.com` at 13:40 and `openwrt-project.org` at
  15:04 UTC. The last is eleven minutes before that name's registration time; an authority may
  set a validity start before the moment of issue.
- `lede-openproject.org` also has a certificate from GoDaddy dated 4 July 2025 07:54 UTC, about
  half an hour after it was registered there. The certificates of 5 July above, for
  `adxinsight.com` and `adsanalypro.com`, are from DigiCert, and `adsanalypro.com` has another
  from 7 July. Whose they were, the records do not say.
- The group-1 domains got their first certificates under the present registrations on 8 December
  2025 at 07:30 and 07:36 UTC, six minutes apart. The second-stage files they serve were last written on 9 December 2025 at
  02:26:24 GMT.
- Every certificate names only the domain and its wildcard (once also `www.adsanalypro.com`): no
  other host name shows in the records.
