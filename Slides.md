---
theme: uncover
marp: true
paginate: true
---
<style>
:root {
    font-family: 'Atkinson Hyperlegible'
}
h1, h2, h3, h4 {
    margin-bottom: .66em;
}
.joke {
    font-size: 20px
}
.hidden {
    opacity: 0;
}
div.twocols {
  margin-top: 35px;
  column-count: 2;
}
div.twocols p:first-child,
div.twocols h1:first-child,
div.twocols h2:first-child,
div.twocols ul:first-child,
div.twocols ul li:first-child,
div.twocols ul li p:first-child {
  margin-top: 0 !important;
}
div.twocols p.break {
  /* break-before: column; */
  margin-top: 0;
}
</style>

<style scoped>
p {
  font-size: 24pt
}
</style>

# How to Never Be Hacked Ever Again

Willow Dimmer

---

# *Everyone has been LYING to you*

3 Steps to Complete Cybersecurity

---

### 3 Steps to Complete Cybersecurity

1. Collect all your internet-connected devices

---

### 3 Steps to Complete Cybersecurity

1. Collect all your internet connected devices

2. Go to a high ambient noise enviroment (i.e. by a river)

---

# 3. Throw everything in the river and live in the woods

---

# Thank you!

---

---

<style scoped>
p {
  font-size: 24pt
}
</style>

# How to Never Be Hacked Ever Again **(Maybe)**

Willow Dimmer

---

### This talk contains links to resources and tools.

There will be a slide at the end that takes you to a full list. Feel free to take pictures and scan QR codes as we go, but don't worry about missing anything.

---

# There is no way to be 100% safe

---

![bg contain](./images/troy-hunt.png)

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
    }
</style>

# Troy Hunt Got Hacked

1
2
3

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
    }
</style>

1
2
3
4
5
6

# Cars Sell Your Location

![bg contain](./images/gm-data.png)

---


<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
    }
</style>

![bg contain](./images/att-leak.png)

1
2
3
4
5

# Companies Leak Your Data

---

![bg left:36.4% contain](./images/red-team-blues-cover.jpg)

# Red Team Advantage

> When you're on the blue team, you've got to be perfect, and the red team merely has to find a single mistake.

---

# There is no way to be 100% safe

But we *can* choose what we prioritize,
and we can make things saf**er**

---

#### How to Never Get Hacked Ever Again **(Maybe)**

  1. What Do You Want to Protect?
  2. Who do you want to protect it from?
  3. How likely is it that you will need to protect it?
  4. How bad are the consequences if you fail?
  5. How much trouble are you willing to go through?
  6. Who are your allies?

---

![bg right:33% contain](./images/eff-threat-modeling-qrcode.png)

# This is **Threat Modeling**

Based on a guide by the Electronic Frontier Foundation

---

![bg](./images/ssd-website.png)

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 40.6px;
    }
</style>

1
2
3
4
5
6
7
8
9
0


# ssd.eff.org

---

# This applies to more than just surveillance

---

#### This applies to more than just surveillance

- Do your bank account and your Neopets account need the same level of security?

- Are you willing to take a DNA test to sign into your email?

- Are you trying to stop random ransomware, or a targeted nation state hacker?

- Are you a target?

--- 

# Structure of today's talk

1. Threat Modeling Step By Step with:
 - Personal Examples
 - A Case Study for a Union Organizer
2. Questions
3. Tools I Use Every Day*

---

# 1. What Do You Want to Protect?

---

#### 1. What Do You Want to Protect?

- **Essential Accounts:** Email, Finances, Health Care, Cloud Backups, Business Accounts

- **Private Data:** Messages, Photos, Browsing History, Health Data, Location Data, Social Media Data, Aggregated Data

- **Data Ownership:** Photos, Email, Media (Games, Music, Books, etc), Messages

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg contain](./images/google-banning-dad.png)
1
2
3
4
5
6
7

# Google Banned a Father

---

#### 1. What Do You Want to Protect? **(Examples)**

- **Willow's Example:** Email, Finances, Messages, Browsing History, Aggregated Data, Photos

- **Union Organizer Example:** Email, Messages, Business Accounts, Browsing History, Social Media Data, Location Data

---

# 2. Who do you want to protect it from?

---

#### 2. Who do you want to protect it from?

- Random Hackers
- Law Enforcement
- Advertisers / Data Brokers
- Your Boss <span class="joke">(:notes: Solidarity Forever :notes:)</span>
- Your Landlord
- Nosy "Friends"
- Adverserial Governments

---

# There is no way to be 100% safe

---

![w:900px](./images/xkcd-wrench.png)

xkcd.com/538

---

#### 2. Who do you want to protect it from? **(Examples)**

- **Willow's Example**: Data Brokers, Random Hackers, Law Enforcement

- **Union Organizer Example:** Their Boss, Law Enforcement, Nosy Co-Workers

---

# 3. How likely is it that you will need to protect it?

---

#### 3. How likely is it that you will need to protect it?

> While your mobile phone provider has the capability to access all of your data, the risk of them posting your private data online to harm your reputation is low. 
>
> It is important to distinguish between what might happen and the probability it may happen. ... [W]hich threats [are you] going to take seriously, and which may be too rare, ... too harmless, or too difficult to combat to worry about[?]

---

#### 3. How likely is it that you will need to protect it? **(Examples)**

- **Willow's Example:** My password manager is backed up on a flash drive in my appartment.

- **Union Organizier Example:** My boss is looking through my browsing data for an excuse to fire me.

---

# 4. How bad are the consequences if you fail?

---

#### 4. How bad are the consequences if you fail?

- **Bank Account:** Losing large sums of money
- **Email:** Losing access to other accounts through password resets
- **Photos:** Possible ransom or blackmail, emotional loss
- **Neopets Account:** Losing hard earned Neopoints

---

#### 4. How bad are the consequences if you fail? **(Examples)**

- **Willow's Example:** Had my Spotify account hacked in 2019, random songs appeared on my Liked Songs

- **Union Organizer's Example:** Improperly secured messaging server exposed coworkers to retaliation

---

# 5. How much trouble are you willing to go through to try to prevent potential consequences?

---

#### 5. How much trouble are you willing to go through?

- Are you willing to switch email providers?

- Are you willing to type in 2FA every time you log in?

- Are you willing to stop using Google Maps? <span class="joke">(I'm not!)</span>

- Are you willing to have fewer features in exchange for more secure / open software?

---

#### 5. How much trouble are you willing to go through? **(Examples)**

- **Willow's Examples:**
  - Not willing to open up my car dashboard and remove a fuse
  - Not willing to stop using Google Maps
  - Am willing to host my own photo backup solution

---

#### 5. How much trouble are you willing to go through? **(Examples)**

- **Union Organizer Example:**
  - Is willing to use encrypted messaging 
  - Is willing to use a VPN at work
  - Not willing to delete social media accounts

---

# 6. Who are your allies?

---

#### 6. Who are your allies?

- Who do you trust with emergency passwords?
- Who will switch apps or services with you?
- Who do you share location data with?
- Who do you share accounts with?
- What organizations and tools do you trust?

---

#### 6. Who are your allies? **(Examples)**

- **Willow's Examples:**
  - My brother has emergency access to my password manager
  - I knew which friends would switch to Signal to message me

- **Union Organizer Example:**
  - Sharing an email account with co-organizers
  - Asking other organizations for op-sec support (i.e. EFF)

---

# There are no universal answers, but these are good starting questions.

---

# Thank you! :wave:

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
</style>

![bg left:33% contain](./images/githubrepo-qrcode.png)

# Links + Slides

github.com/deadnamedimmer/
NeverGetHackedTalk

<!-- ---

![bg right:33% contain](./images/eff-threat-modeling-qrcode.png)

# This is **Threat Modeling**

### More info at **ssd.eff.org**

---

# Tools and services :tada:

---

## These are all tools that I use (or have used) personally.

You don't have to use any of these, but they introduce some of what is out there, and can hopefully get you thinking.

---

### Tools and services
<div class="twocols">

- Password Manager
- VPN
- Private Email
- Email Aliasing
- 2FA

<p class="break"></p>

- Secure messaging
- Private web browsers
- Private operating systems
- Anti-virus
- Alternatives to big tech

</div>

 -->

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:70%](./images/bitwarden-logo.png)
![bg w:60%](./images/bitwarden-qrcode.png)

# Password Manager
1
2
3
4
5
6
7

## bitwarden.com

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:90%](./images/mullvad-logo.png)
![bg w:90%](./images/mullvad-qrcode.png)
![bg w:170%](./images/protonvpn-logo.jpg)
![bg w:90%](./images/protonvpn-qrcode.png)

# VPN

1
2
3
4
5
6
7

## <span class="hidden">.</span> mullvad.net <span class="hidden">......</span> protonvpn.com

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:80%](./images/protonmail-logo.jpg)
![bg w:60%](./images/protonmail-qrcode.png)

# Private Email

1
2
3
4
5
6
7

## proton.me/mail

---

<style scoped>
    p {
        font-size: 55px;
    }
</style>

# Rank these attributes:

<span class="hidden">.</span>Security
Privacy
Ease of Use / Reliability

---

<style scoped>
    p {
        font-size: 55px;
    }
</style>

# Willow's Email:

<span class="hidden">.</span>1. Security
2. Privacy
3. Ease of Use / Reliability

---

<style scoped>
    p {
        font-size: 55px;
    }
</style>

# Willow's GPS/Navigation:

<span class="hidden">.</span>1. Ease of Use / Reliability
2. Privacy
3. Security

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:70%](./images/simplelogin-logo.jpg)
![bg w:90%](./images/simplelogin-qrcode.png)
![bg w:90%](./images/firefoxrelay-logo.png)
![bg w:90%](./images/firefoxrelay-qrcode.png)

# Email Aliasing

1
2
3
4
5
6
7

### <span class="hidden">...</span>simplelogin.io <span class="hidden">..........</span> relay.firefox.com

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:70%](./images/bitwarden-logo.png)
![bg w:90%](./images/bitwarden-qrcode.png)
![bg w:140%](./images/enteauth-logo.png)
![bg w:90%](./images/enteauth-qrcode.png)

# 2FA

1
2
3
4
5
6
7

## bitwarden.com <span class="hidden">........</span> ente.io/auth

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:120%](./images/signal-logo.png)
![bg w:60%](./images/signal-qrcode.png)

# Secure Messaging

1
2
3
4
5
6
7

## signal.org

---

### Why not {other chat service}?

- **Whatsapp:** Started inserting ads, owned by Facebook, uses Signal encryption anyway
- **Facebook Messenger:** Facebook mining data on who you talk to
- **iMessage:** Not E2EE with non-Apple devices

---

### Why not {other chat service}?

- **Telegram:** Only secret chats are E2EE (no group chats), "rolled their own encryption"
- **Snapchat:** Not E2EE, mines usage data for ads
- **SMS:** Not encrypted at all
- **RCS:** Only encrypted between two Android devices both using Google Messages

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:50%](./images/firefox-logo.png)
![bg w:90%](./images/firefox-qrcode.png)
![bg w:70%](./images/librewolf-logo.png)
![bg w:90%](./images/librewolf-qrcode.png)

# Private Browsers

1
2
3
4
5
6
7

## <span class="hidden">..</span> firefox.com <span class="hidden">........</span> librewolf.net

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:130%](./images/ublockorigin-logo.png)
![bg w:90%](./images/ublockorigin-qrcode.png)
![bg w:80%](./images/privacybadger-logo.png)
![bg w:90%](./images/privacybadger-qrcode.png)

# Browser Extensions

1
2
3
4
5
6
7

### <span class="hidden">.</span>ublockorigin.com <span class="hidden">.....</span> privacybadger.org

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:120%](./images/grapheneos-logo.png)
![bg w:90%](./images/grapheneos-qrcode.png)
![bg w:100%](./images/objectivesee-logo.png)
![bg w:90%](./images/objectivesee-qrcode.png)

# Private Operating Systems

1
2
3
4
5
6
7

### <span class="hidden">.</span>grapheneos.org <span class="hidden">.....</span> objective-see.org

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
    p {
        opacity: 0;
        font-size: 41px;
    }
</style>

![bg w:55%](./images/malwarebytes-logo.png)
![bg w:60%](./images/malwarebytes-qrcode.png)

# Anti-virus

1
2
3
4
5
6
7

## malwarebytes.com

---

#### Alternatives to Big Tech

- **Proton.me**: Cloud Drive, Email, Photos, VPN

- **DuckDuckGo.com:** Free, private search engine
- **Ente.io:** E2EE photo backup
- **Libro.fm:** DRM free audiobook store + player that supports your local bookstore
- **OnlyOffice.com:** Free, open source Office suite
- **Nextcloud.com:** Self-hostable private personal cloud
- **Selfh.st:** List of self hostable alternative tools

<!-- ---

# There is no way to be 100% safe

But we *can* choose what we prioritize,
and we can make things saf*er* -->

---

<style scoped>
    h1 {
        color: white;
        background: black;
    }
</style>

![bg left:33% contain](./images/githubrepo-qrcode.png)

# Links + Slides

github.com/deadnamedimmer/
NeverGetHackedTalk