## Overview

Tracks the overall requirements for the Judo management application.

## Plan

```mermaid
flowchart LR
member[Membership Management]
shiai_d[Shiai Data]
kata_d[Kata Data]
clinic_d[Clinic Data]
club_d[Club Data]
kata[Kata Management]
shiai[Shiai Management]
club[Club Management]
clinic[Clinic Management]
reg[Registration and Payment]
event[Event Management]
member --> event
event --> shiai_d --> shiai
event --> kata_d
event --> club_d --> club
event --> clinic_d --> clinic
member --> reg
kata --> kata_d
```

## Membership management

First area to tackle as this is foundational to any other capabilities. Can replace Trackie and allow systems in other areas store the data.

- [Member Tracking](/apparentvisuals/judo-management/issues/1)
- [Registration and Payment](/apparentvisuals/judo-management/issues/2)
- [Event Management](/apparentvisuals/judo-management/issues/3)
    - tournaments
    - clinics 2️⃣
- [Member Views](/apparentvisuals/judo-management/issues/4)
    - members
    - club
    - provincial
    - national
- [Event Linking](/apparentvisuals/judo-management/issues/5)
    - [Shiai Data Support](/apparentvisuals/judo-management/issues/6)
    - [Kata Data Support](/apparentvisuals/judo-management/issues/7)
    - [Clinic Data Support](/apparentvisuals/judo-management/issues/8)
    - [Club Data Support](/apparentvisuals/judo-management/issues/9)

## Shiai Management

Should use existing software during initial development. Add enough to member management so that results can be tracked for members, viewable by clubs, Provincial and National. Provide connectivity via JC number, enough to provide integration with judoshiai and replace later.

- judoshiai
- https://smoothcomp.com/en
    - bracket builder
        - single/double elimination
        - round robin
        - other types
    - registrations
    - live streaming
- Referee management 2️⃣ 

## Kata Management

Existing software, add enough to sync results to membership management under member profiles with the same capability as tournament. Provide connectivity via JC number, enough to allow integration with kata judging software.

- Tournaments
- Training
- Allow registrations to transfer seamlessly between this and membership management
- Judge management 2️⃣ 

## Club Management

Allow clubs to track its members and viewing of tournament results, membership status, etc. Provide connectivity via JC number, enough to provide integration with other existing software and tackle this later if needed.

- https://cloudgenda.com
    - Calendar 
    - Member Management
    - Programming
    - Member Portal
    - Communication