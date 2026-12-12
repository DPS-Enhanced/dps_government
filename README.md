# dps_government

City government for Del Perro Sands, on Qbox and FiveM for GTAV Enhanced.

> **Status: design only.** There is no code in this repo yet. This README holds the whole idea so
> nothing is lost. Each part says whether it is **decided**, **open** or **done elsewhere**.
> Nothing here is built until the owner agrees that stage.

## What it is for

A player is elected mayor and runs the city's money. The mayor sets taxes, fees and fines, and
decides where the money goes. Every choice has a price that the city can see and feel.

- Higher fees fill the city account, but they cost the voters.
- Lower taxes are popular, but departments run short.
- A city that is not maintained slowly falls apart: worn roads, power cuts.
- A mayor who oversteps can be removed by the players.

The city also becomes a customer. It pays local businesses for real work through contracts, so
businesses have a reason to care who is in office.

## The loop

1. **Money comes in.** Taxes, fines, fees, licences.
2. **It lands in the city account.** The mayor can see it.
3. **The mayor splits it.** Budgets for police, fire, medics and city works. Contracts for
   businesses. Aid for people.
4. **The city feels it.** Good roads and steady power, or worn cars, dark streets and unpaid
   workers.
5. **Voters judge it.** They can vote the mayor out.

## One rule that keeps it small

**This resource sets the numbers and holds the money. It does not rebuild what the server already
has.** Before any part is built, we check what the installed scripts already do and use that. New
code is written only for a real gap. See "What we reuse".

## Offices

Decided. There is no city council: it is too much for the number of players.

| Office | How they get it | What they do |
|---|---|---|
| **Mayor** | Elected by the players | Sets taxes, fees and fines, inside limits the server owner sets. Splits the budget. Awards contracts. Boss of city works. Sends city announcements. Chooses the district attorney. |
| **Judge** | Elected, on the same ballot as the mayor | Warrants and rulings. Independent of the mayor. |
| **District attorney** | Chosen by the mayor | Brings charges and argues cases. |
| **Police chief** | Earned in the department, as today | Runs the police on the budget the mayor gives. The mayor controls the money, not the job. |
| **Fire chief** | Earned in the department, as today | Runs the fire service on the budget the mayor gives. |

Why a mix. If the mayor chose everyone, each new mayor could replace the chiefs, and nobody would
be independent of the mayor. With this mix the mayor still runs the city but cannot own every
office.

All of these but the mayor already exist in `dps_jobs`: the `judge` job, the top rank of `da`
(District Attorney), `police` (Chief of Police) and `lsfd` (Fire Chief). The server also has a
sheriff, a state police commissioner and a Chief of EMS. They are not offices here unless the
owner says so.

## Elections

**Decided**

- There are no fixed terms. An election opens when the role play calls for it, not on a clock.
- Staff can open an election at any time.
- The game opens one by itself when the mayor:
  - resigns
  - is voted out (recalled or impeached)
  - is banned from the server
  - leaves the server
- The mayor and the judge are on the same ballot.
- One vote for each citizen.

**Open**

- What counts as "leaves the server". A ban is easy to see. Leaving needs a rule, such as not
  playing for a set number of days.
- How a player becomes a candidate: a filing fee, signatures, or both.
- Where people vote: voting places in the world, the phone, or both.
- How long voting stays open.
- Whether the vote is secret.
- Campaign money: donations to candidates, on the public record.

## Removing a mayor

**Decided**

- The players do it. Players sign to start it, then every player votes.
- If the vote passes, the game opens a new election by itself.
- It uses the same voting system as an election, with one yes or no question.

**Open**

- How many signatures start it.
- How long the vote stays open.
- How much of the vote is needed.

## While there is no mayor

**Decided.** Nobody stands in. The city runs down a little until someone is elected.

- **Every rate drops by 2 points and is locked** until the election is over. A 10% tax becomes 8%.
- A rate never goes below zero, or below the lowest limit the owner set.
- **Department budgets drop 4% and are locked** too. Read as: a $100,000 budget becomes $96,000.
  To confirm when budgets are designed.
- So less comes in and departments get less. That is the reason to elect someone soon.

**Open**

- What happens to fees that are a dollar amount and not a percent.

## What the mayor controls

The owner fixes the lowest and the highest each number may go. Inside those limits the mayor
decides. No elected player can wreck the economy.

### Taxes

There is no tax on the server today. Ideas, none decided:

| Tax | How it would work |
|---|---|
| Income tax | A part of each paycheck goes to the city. Could rise with pay. Paychecks are paid in one place in `qbx_core`, so this is one small change. |
| Business tax on income | When money is paid into a business account through `dps_core`, a part goes to the city. Scripts that pay the bank directly are missed. |
| Business tax on what the account holds | On a clock, a part of each business balance goes to the city. Catches every business. |
| Property tax | A home owner pays a small part of the home's price on a clock. Built with rent in `dps_housing`, because both use the same clock. |
| Sales tax | A part of each shop or vehicle purchase. Each shop script must be touched. |
| Vehicle tax | A fee for each owned vehicle. |

How tax is collected is **open**: taken automatically when money moves, filed by hand with
paperwork, or a mix. Filing by hand gives tax forms, late notices and audits, and would give the
"Tax Evasion" charge in the phone's law book something to do.

### Fines and tickets

- **Done:** every fine goes to the city account. See "Done so far".
- The phone's police terminal holds 202 charges with fine amounts. They can already be changed in
  game, by senior police. The mayor would set them instead, or set the limits.

### Fees

Fees the installed scripts already charge, which the mayor could set:

- impound and garage fees
- the fee on a used car sale
- vehicle dealer and mechanic prices
- the fuel price
- licence and permit prices
- business fees, such as a towing licence

Many of these sit in a settings file or in a paid script's database. Each needs its own small link
before the mayor can change it. That is the hard part of fees.

Medical and jail charge nothing today. A fee for either would be new.

### Budgets

- The mayor splits the city account between departments: police, fire, medics, city works.
- Departments live on their budget. They do not keep the fines they write.
- Wages could come from the budget. `qbx_core` can already pay wages from an employer's account.
  That setting is switched off today.
- The mayor sees a report of money in and money out.

### Contracts for local businesses

1. The city posts a contract. For example: "Tow abandoned cars, a set price per car, for two
   weeks."
2. Businesses bid or apply.
3. The mayor picks the winner.
4. The game counts the work. Each tow, repair, delivery or meal is logged by the script that did
   it.
5. The city pays from its account into the business account, with a real-looking contract and
   invoice.

Contracts that fit what the server has or will have: towing and impound, vehicle repair for city
fleets, vehicle supply from dealers, rubbish collection, bus and taxi service, news and public
notices, selling city homes through the real estate agency.

There is room for drama: favours, overcharging, audits, and voters who notice.

### More powers on the list

| Power | Note |
|---|---|
| Licences and permits | Which exist, the price, who may issue and revoke. Today police grant only driver and weapon, by typed command. The phone's ID app already shows six kinds. |
| Subsidies and aid | Paid out of the city account, to a person or a business. |
| Business audits | Read a business's money in and out. Needs business money to go through `dps_core`. |
| City announcements | The phone can already alert every phone. The mayor needs a button. |
| City alert level | Five levels with effects (DEFCON). Nothing like it exists today. |
| Asset seizure | Vehicle impound exists. Seizing money or homes by court order would be new. |
| Government staff | Hire, fire and ranks for people who work for the city, through the normal job tools. |

## City works: where neglect shows

The mayor is the boss of the city job. The money the mayor gives it, and the work the city workers
actually do, decide the state of the city.

### How the budget becomes work

1. **The city always needs maintenance.** Roads, power and the rest wear a little all the time.
2. **The budget pays for the jobs.** Each repair job a city worker takes is paid from the city
   works budget.
3. **Money in the budget means jobs on offer.** A low budget means fewer paid jobs. An empty one
   means none.
4. **No paid jobs means the work is not done.**
5. **Work has to keep up with need.** If repairs fall behind the wear, the city starts to fall
   apart.
6. **Very slowly.** A bad week does not ruin the city. Weeks of neglect do. It recovers the same
   way, through funded work over time.

### What players feel

| If this is neglected | What happens |
|---|---|
| Street repair | Cars wear down faster. |
| Power maintenance | Power cuts: lights go dark in parts of the city. |
| More, to work out | Street lights, traffic lights, water, rubbish, late buses. |

### The fairness rule: no workers, no decay

**Decided.** The wear clock runs only while at least one city worker is in the city. When none are
online, the wear stops. The city is never punished for work that nobody could have done.

### Open

- What is tracked, and how condition is counted.
- How fast things wear, and what a repair job costs.
- Exactly what a worn road does to a car.
- A public report card, so voters can see how the mayor is doing.

## A public record

Idea, not decided. Every rate change, payment and contract is public. Anyone can read it at city
hall or on the phone. It keeps a mayor honest and gives voters something to judge.

## Real-looking paper

Ballots, tax bills, permits, contracts and budget reports should look like real documents that a
player can hold, read and sign. The phone's Files app already does this, and `dps_housing` will use
the same idea for the deed, the sale contract and the lease.

## What we reuse

Checked in the code on the test server on 12 December 2026.

| Need | What is already there |
|---|---|
| City money | The bank keeps an account for each job. `dps_core` pays in and out (`AccountAdd`, `AccountRemove`, `AccountBalance`) and writes each movement to a ledger. The city account, `city`, is made at start. |
| Paper to hold and sign | The phone's Files app. A script can create a document, lock it and ask players to sign it. |
| Bills from the city | The phone's business invoices. Any job can bill a player. The money goes to that job's bank account. |
| Fine amounts | The phone's police terminal: 202 charges, already changed in game. |
| Warrants and court | The phone's police and justice terminals: warrants, court dates, rulings. |
| Announcements | The phone can alert every phone. Weazel News has a Politics section and a breaking news ticker. |
| Hire, fire, ranks | The phone's Services app, for any job boss. |
| Handcuffs, search, armory, garage, impound | `dps_police`. |
| Cameras | City CCTV and bodycams in the police terminal. Security cameras in `dps_police`. |
| Licences | Qbox keeps them on the character. The phone's ID app shows them. |
| Polls | The phone's Squawk app has polls. Not a real election: one vote for each account and not each citizen, no voter list, no secret vote. |
| A second screen | `sd-tablet` shows the phone's apps on a tablet. |

Three of the owner's own scripts fit this and are not on the test server yet. They were written
for the old server and must be checked before they come over:

- `dps-cityworker`: drive to a spot and repair things, paid for each task. The base for city works.
- `dps-towjob`: a tow job with dispatch and impound. The base for towing contracts.
- `dps-services`: ask for a tow on the phone.

## What is new

The parts nothing on the server does today:

- taxes, and moving a fee into the city account
- budgets, and paying departments from them
- real elections, and removing a mayor
- the mayor's job and a city hall
- one screen for the mayor
- city condition and what it does to cars and lights
- contracts
- the city alert level

**The screen.** The suggestion is a government app on the phone and tablet, next to the police and
justice terminals, and not a separate script with its own screen. The rates themselves would live
in a tax service in `dps_core`, so every script asks one place "what is the rate?". Open until the
owner agrees.

## Done so far

In other repos, on 12 December 2026. On the test server, not yet tried in game.

- **Business money is in the bank.** `dps_core` pays a job's money into that job's bank account,
  where the boss can see it.
- **The city account exists.** `city`, made in the bank by `dps_core` at start.
- **Every fine goes to the city.** Fines, bills and speed camera fines from `dps_police`, and fines
  from the phone's police terminal. Before, the first three went to the officer's department and
  the last went to nobody.
- **Bosses can reach their business account.** The bank's settings list each job's boss rank.

## Faults found on the way

- It looks like no judge can make a ruling. The `judge` job has one rank, and the court settings
  appear to need a higher one. To be tried in game.
- The phone's Services directory lists job names that are not the DPS job names.

## Build order

Each stage works by itself. The owner agrees each one before it starts.

1. **Tax service and city account.** In `dps_core`. Rates set by the owner, inside limits. The city
   account is done.
2. **First money in.** Income tax and business tax. Fines are done.
3. **The mayor's job and screen.** See the account, change rates inside the limits.
4. **Budgets.** Split the money between departments.
5. **Elections and removal.** Candidates, voting, removal. Opened by staff or by the game.
6. **City works.** Bring over the city worker job, then add condition and its effects.
7. **Contracts.** Starting with towing, once the tow job is over.
8. **Licences, aid, audits, alert level.** One at a time.

## Risks

- **Abuse of power.** Answered by the owner's limits, removal by vote and the public record.
- **A small server.** The city must still work with no mayor. Decay stops when no city worker is
  online, and is slow when one is.
- **Paid scripts that skip us.** Some pay the bank directly. Their fees can be taxed only at the
  account, not at the sale.
- **Size.** This is the biggest thing planned. It is built in stages that each work alone.

## Requirements

None yet. When there is code, it will need `qbx_core`, `dps_lib` and `dps_core`, like every DPS
resource. It will call Qbox directly and name no paid script.

## Install

Nothing to install yet.

## Configuration

Nothing to set yet. The plan is one settings file with a comment on every option: each rate, its
lowest and highest limit, the 2 point and 4% drops with no mayor, and the speed of decay.

## Recent changes

- **12 December 2026.** The repository is started. This README holds the full idea. No code.
