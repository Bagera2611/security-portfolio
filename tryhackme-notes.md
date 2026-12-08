# TryHackMe notes: four beginner rooms

These are my learning notes from four TryHackMe rooms I finished on 7 December 2026: Introductory Networking, DNS in Detail, Offensive Security Intro and Careers in Cyber.

I first studied these same topics back in 2022. I came back to them now to build the basics properly, because my IT work showed me where my gaps are.

These are notes about what I understood. They are not walkthroughs. I did the rooms as guided beginner rooms, with help from a study assistant when I got stuck.

## Introductory Networking

This room covers the OSI model, the TCP/IP model, encapsulation, and four tools we use every day: ping, traceroute, WHOIS and dig.

What I did: I went task by task. For each layer I read the description, then matched it to the right name and to a real example, like a cable, an IP address or a web request. The later tasks asked what each tool shows you and which switch does what, and what a domain record tells you about its owner.

What was hard: a few questions describe two layers in a way that sounds almost the same, and I picked the wrong one more than once, then had to go back and redo the answer. Small things cost me time too. The answer boxes already had underscores in them, so my answer was too long, and once my keyboard was still on Arabic. The site also told me "you are going too fast" and turned my correct answers red. I had to slow down, clear the box and send the same answer again.

In real work: when a user says "the network is down", this is the order you check things in. Cable and link first, then IP address, then name resolution, then the application. Without that order you are only guessing.

## DNS in Detail

This room explains what DNS does: how a name like a website address becomes an IP address a computer can use. It covers the DNS hierarchy, the main record types (A, AAAA, CNAME, MX, TXT), TTL, and a DNS lookup tool you use inside the room.

What I did: I worked through the hierarchy, then used the room's DNS tool to send real lookups and read the answers that came back in the terminal output. I sent lookups with different record types and compared what the tool returned with what I expected.

What was hard: I mixed up which record type does what. At one point the tool was still set to the wrong record type, and I was waiting for an answer it could never give me. I also expected a value from memory instead of reading the screen, and the tool showed something different. That was the moment that stuck: the tool is the truth. Read its output, then think, not the other way round.

In real work: users report "the website is down" when the real problem is DNS. Checking records, mail settings and TTL is normal daily work when a company changes a domain or moves email.


## Offensive Security Intro

This room explains the difference between offensive and defensive security, then lets you try a small attack in a safe, fake company. You look for a page the site does not show you, and you use it to see what an attacker could do with it.

What I did: I answered the terms question first, then opened the practice site. I used a scanning tool in the room's terminal to find pages that were not linked anywhere on the site, compared the result with what I could already see, and then used the page I found to move money in the test bank account. Seeing the balance change made the point better than any definition.

What was hard: small things cost me time. I could not find where to type my answer on the page and spent several minutes looking for the box. Then the scan returned two addresses and I had to pick the one that was not already visible. I copied one answer with extra brackets and it was marked wrong.

In real work: this is why you must know every page your own systems expose. A page nobody links to is still reachable, and scanning your own systems with permission is normal practice.

## Careers in Cyber

This room is about the jobs in security: what each role actually does all day, which skills each one needs, and how people choose between them.

What I did: I read the role descriptions and answered the quiz questions about the field: that many roles are still unfilled, that attacks reach hospitals and power grids and not only tech companies, and that the right role depends on how you like to work. I also completed the short careers quiz at the end.

What was hard: nothing technical here. The hard part was the reading in English, and the fact that I have not held a security role yet, so I was answering from the descriptions, not from my own experience.

In real work: this is the room that helps me answer "why security, and which role?" in an interview. For me the answer is network security and SOC work, because it builds on the networking I already do.

## What I'm doing next

Next I keep going with my Cisco labs, one lab at a time, and I write each one up in this repo.

After that I continue the CCNA track: IPv6, then network security topics, then a full company-style lab from start to finish.

## HTTP in Detail (completed 8 Dec 2026)

What the room covered:
- HTTP is how a browser talks to a web server: a request goes out, a response comes back.
- A request has a first line (method, path, version), then headers, and sometimes a body.
- Methods: GET reads, POST creates, PUT updates, DELETE removes.
- Status codes: 200 OK, 201 Created, 301 Moved Permanently, 302 Found, 400 Bad Request, 401 Not Authorised, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 500 Internal Server Error, 503 Service Unavailable.
- Headers that matter: Host, User-Agent, Content-Type, Content-Length, Accept-Encoding, Cookie, Set-Cookie, Cache-Control.
- Cookies: the server sends Set-Cookie, and the browser sends Cookie back on the next request. That is how a site remembers you are logged in.
- I practised building requests in the room's request emulator: method, path and query parameters.

Why it matters for a SOC analyst:
- Most evidence in an investigation is requests and responses: what the client asked for and what the server gave back.
- A 401 and a 403 look similar but mean different things: not logged in, versus logged in but not allowed. That difference changes how an incident is written up.

Next: Intro to Logs, then SOC Fundamentals.

```
## Intro to Logs (8 Dec 2026)

Completed: 7 tasks, 96 points.

### What a log actually is
A log is a record of events: who did what, when, and where. On its own a
single line means little, but a sequence of lines tells the story of an
incident. This is why the first move in any investigation is to find the
right log file, not to guess.

### Time has to be trusted first
If the machines are not synchronised (NTP), the timestamps lie and the
timeline you build is wrong. You will not notice while reading, so time
synchronisation is a prerequisite for analysis, not a detail.

### Collection: rsyslog
Instead of logging into every server one by one, rsyslog forwards logs to
one central place. Rules are written as config files in /etc/rsyslog.d/,
one per service, each pointing at its own log file. A SIEM then reads from
that central point.

### Retention: logrotate
Logs grow forever unless something rotates them. logrotate keeps a set
number of compressed copies and deletes the oldest. Two settings matter:
how often it rotates (hourly, daily...) and how many versions are kept.
Fewer copies means less disk, but also less evidence when you need it later.

### What I found in the exercise
- The sshd log showed one username failing to log in over and over. That
  pattern is brute forcing, and the username itself is the clue.
- The cron log showed root running a shell command that connects out to an
  external address. That is a reverse shell: the server itself opens the
  connection to the attacker, so nothing looks like an inbound attack. The
  log is what exposed it.

### Parsing terms
Normalisation: standardising parsed fields into one readable, queryable
format. Enrichment: adding context to those fields (who owns the IP, which
asset it is) so you can analyse activity around one address. Raw text with
no date field cannot be filtered at all, which is why parsing comes first.
```
```
## SOC Fundamentals (8 Dec 2026)

Completed: 7 tasks, 128 points.

### What a SOC is
A Security Operations Center is not a tool, it is a team with three
pillars: People, Process, Technology. Take away any one of them and the
detections pile up unread. Its capabilities are detection, monitoring and
response.

### People (who does what)
- SOC Analyst Level 1: first responder. Takes every alert, does the basic
  triage, decides if it is harmful, and reports it.
- SOC Analyst Level 2: goes deeper, correlates data from several sources.
- SOC Analyst Level 3: hunts proactively and handles incident response:
  containment, eradication, recovery.
- Security Engineer: deploys and configures the security solutions.
- Detection Engineer: writes the rules the solutions alert on.
- SOC Manager: owns the processes and reports posture to the CISO.

### Process: the 5 Ws
Triage answers five questions about every alert: What happened, When,
Where, Who, and Why. The answers become a ticket with evidence, and that
ticket is what gets escalated. A ticket without evidence is a guess.

### Technology
SIEM collects logs, correlates them and raises alerts. Firewalls, EDR/AV
and similar tools enforce and detect. A SIEM does not block anything by
itself, it tells a human to look.

### What the lab taught me
- A port scan alert from 10.0.0.8 looked like an attack. It was the
  vulnerability assessment team scanning their own network: Intended, not
  malicious. Escalating it as an intrusion would have been the wrong call.
- Context is the whole job. The same activity is an incident or a routine
  test depending on who ran it, from where, and why.
- An alert is closed with evidence, not with an opinion.
```
