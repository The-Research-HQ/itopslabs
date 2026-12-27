# IT disaster recovery plan

From IT Ops Labs: https://itopslabs.com/backup/disaster-recovery-plan/
Last updated 2026-12-25. Open the page for the newest version, the sources and the free file.

**[Download the disaster recovery plan as a Word file](https://itopslabs.com/downloads/it/disaster-recovery-plan-template.docx)**. It holds the empty plan and the filled example below. We do not ask for an email address.

A plan is good if a colleague who didn't write it can start with it at seven in the morning. That is the standard for everything on this page. It covers IT systems in a small office. For the choice between a plain backup and a standby in the cloud, see [backup and disaster recovery](https://itopslabs.com/backup/disaster-recovery/).

## What the plan has to answer in the first hour

| Question | Bad answer | Good answer |
|---|---|---|
| Who decides that this is an emergency? | "Management" | Two names with mobile numbers, and the second may decide alone |
| Do we switch things off? | "Depends" | In an attack: unplug the network, leave computers on, call the provider |
| What comes back first? | "Critical systems" | A numbered list |
| Which copy do we use? | "The backup" | The NAS in the storeroom, or the cloud copy if the NAS is affected |
| Who gets the login for the backup? | "IT has it" | A sealed envelope in the safe, and one at the managing director's home |

Paul Kirvan, who audits such plans, says that a small company may need no more than ["a few pages of who to call and what systems to fix first."](https://www.techtarget.com/data-technologies/tip/Example-disaster-recovery-plan-for-small-businesses) His own template has 14 sections and allows you to drop the ones that don't apply. We agree with the sentence and start from there. For attacks, [CISA's guide](https://www.cisa.gov/stopransomware/ransomware-guide) adds two points that belong in every plan: keep encrypted copies offline and look for malware before you rebuild from them.

## The template: seven sections

1. **People.** Decision maker, deputy, IT lead, service provider, insurer, internet provider. Phone numbers, not only email addresses.
2. **Systems in order.** Each with an owner, the time it may be down and the work it may lose.
3. **Backups and keys.** Where each copy is, who can open it and where the encryption password is kept.
4. **First hour.** Five to seven steps for a failure and a second list for an attack.
5. **Restore steps.** One page per system: source, target, commands or menu path, test, expected time.
6. **Messages.** Two prepared texts, one for staff and one for customers.
7. **Tests and changes.** Date, what was tested, measured time, what was corrected.

The two numbers in section 2 are known as RTO and RPO. Our guide to [RPO and RTO](https://itopslabs.com/backup/rpo-vs-rto/) shows how to set them with the people who own the work.

## The same plan, filled in for an office of 22 people

The company is invented. It has two servers, laptops, Microsoft 365, a NAS in the storeroom and a second copy in the cloud.

### Sections 1 to 3

| Role | Name | Deputy |
|---|---|---|
| Decides | Managing director | Head of accounting |
| Leads the recovery | IT lead | Contact at the service provider |
| Talks to customers | Head of sales | Office manager |

| Order | System | Owner | May be down | May lose | Copies |
|---|---|---|---|---|---|
| 1 | Internet and sign-in | IT lead | 2 hours | Nothing stored | Mobile router in the storeroom |
| 2 | Accounting and orders, 300 GB | Head of accounting | 8 hours | 5 hours of work | NAS every 4 hours, cloud every night |
| 3 | File server, 1.2 TB | Head of projects | 24 hours | 1 day | NAS and cloud every night |
| 4 | Laptops | Each user | 2 days | 1 day | Synced folders, two spare laptops |

Email isn't on the list because Microsoft 365 runs elsewhere. It belongs in the plan all the same, as the channel you use for messages while the servers are down.

### Section 4: the first hour

| If something failed | If it looks like an attack |
|---|---|
| 1. IT lead confirms what is down | 1. Unplug the internet and the NAS |
| 2. Decision maker is called, time is noted | 2. Leave the computers running, touch nothing else |
| 3. Mobile router if the internet is down | 3. Call the decision maker, the provider and the insurer |
| 4. Choose the copy: NAS first | 4. Choose the copy: cloud, from before the attack |
| 5. Staff get message 1 | 5. Staff are told by phone, not by email |

### Section 5: restore steps for accounting

1. Start the spare host in the storeroom.
2. Sign in to the backup console with the account from the envelope.
3. Pick the newest copy that the head of accounting confirms as good.
4. Restore the server to the spare host. Expected time from the NAS: 50 minutes.
5. The head of accounting opens the last three invoices and compares them with the paper copies.
6. Note the time and send message 2.

## Check the times before you sign the plan

A target is a wish until you have done this sum. It uses the data size, the line and the steps around the restore. We assume one hour to notice and decide, two hours to get the spare host ready and one hour to check each system. Copies travel at 80% of the line speed: 1 Gbps from the NAS and 100 Mbps from the cloud.

| System | Target | From the NAS | From the cloud |
|---|---|---|---|
| Accounting, 300 GB | 8 hours | 1 + 2 + 0.8 + 1 = 4.8 hours | 1 + 2 + 8.3 + 1 = 12.3 hours |
| File server, 1.2 TB, after accounting | 24 hours | 4.8 + 3.3 + 1 = 9.2 hours | 12.3 + 33.3 + 1 = 46.7 hours |

With the NAS the plan holds. In a fire or an attack the NAS is gone or unsafe, and both targets are missed. The company now has three honest choices:

- **Accept it.** Write "8 hours, or 13 after a fire or an attack" and let the management sign that.
- **Shrink the first restore.** Keep the accounting data apart from old archives. At 100 GB the cloud restore takes 2.8 hours and the system is back after 6.8.
- **Pay for speed.** A faster line, a shipped disk or a [standby in the cloud](https://itopslabs.com/backup/disaster-recovery/).

Do the sum again when the data has grown by a quarter.

## Order of recovery and who decides

The loudest department is not the most urgent one. Three questions settle the order:

1. What stops us from earning or paying money today?
2. Which other systems does this one need? Sign-in and network come before every application.
3. Which work can be done on paper for a day?

The management decides, and it does so before the outage. During one, the IT lead should only have to follow the list. Print the date and the signature under the table, so that nobody changes the order on the phone.

The templates we read leave this point open. [Ontrack](https://www.ontrack.com/en-ie/blog/writing-a-disaster-recovery-plan-for-your-small-business-free-template) describes five parts without sample content, and [monday.com](https://monday.com/blog/task-management/disaster-recovery-plan-template/) names seven components without a filled example. An empty field labelled "priority" is where most teams stop writing.

## Tests and when to update the plan

| Test | How often | Pass means |
|---|---|---|
| Restore one file and one mailbox | Every month | Done by someone who didn't write the plan |
| Restore one server to the spare host | Every quarter | Works within the time in section 5 |
| Walk through the plan at a table | Every year | Every person with a role was there and every phone number was called |
| Recover from the cloud copy only | Every year | Measured time replaces the calculated one |

Change the plan on the same day when a person with a role leaves, a server is replaced, the backup product changes or a test takes longer than planned. In all other cases look at it once a year. Your backups should pass the [3-2-1 rule](https://itopslabs.com/backup/3-2-1-rule/) first, since no plan helps without a copy that survived.
