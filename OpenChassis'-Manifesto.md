# OpenChassis' Manifesto


## Purpose of this page:
This page was created to provide greater insight into the reasons OpenChassis came about, as well as what OpenChassis hopes to become.

***

## Inspiration of OpenChassis:

>OpenChassis was inspired by firsthand experience in the difficulty of creating proper feeling physics approximations for wheeled vehicles in Roblox. All across the devforum, youtube, reddit, and scriptinghelpers; I was encountering a seemingly endless supply of the issues I was or had been plagued with. The only two viable options were [A-Chassis](https://www.roblox.com/library/1218274008/A-Chassis-6-72-T-by-Novena) and [SS6](https://www.roblox.com/library/759112322/SS6-Build-L025-SUSPENSION), which had a myriad of problems ranging from massive security holes allowing for any arbitrary block of code to run on the server, as well as a rather inefficient rig structure and use of informally deprecated pre-PGS bodymovers.
>
>I set out to create my own chassis, never intending for it to be public access. I knew I wanted it to feel as close to the real sensations and response of a real car and fix lots of the problems I disliked in A-Chassis and SS6. Naively assuming roblox physics couldn't handle the feel I was looking for; I dove headfirst into papers and source code of games approaching the problem entirely from scratch. With some good advice stopping me from wasting my time attempting a full physics simulation applied to a completely anchored chassis, I set out to explore the use of the new-to-me Bullet implementation.
>
>My chassis took shape over 5 major versions of rigs, starting with real suspension geometry rigid body simulation using constraints, and slowly getting simpler, ending with the minimalist rig used in OpenChassis. The latest rig consists of only 2 parts joined by a SpringConstraint and a CylindricalConstraint. The complex rigs served better as helicopters, and when I tested the 5th version I was stunned at how well the driving felt in the awful buggy mess of a temporary test input handler.
>
>Satisfied with a rig, I put together a rather rudimentary system with a basic approximation all factors involved with calculating the wheel specific CylindricalConstraint's motor torque, and slight manipulation of Friction and FrictionWeight properties of the wheel collider parts. As the system grew, I kept thinking back to A-Chassis and SS6, and how an open source public use version of my system might look. I continually noticed other developers struggling with creating a physics driven chassis, and finally let the open source desires get the best of me, leading to the creation of OpenChassis

\- ZachCurtis / InfinityDesign

***

## Goals of OpenChassis:
The initial goals of OpenChassis can be split into 2 categories: short-term and long-term.
### Short-Term:
* Scripter oriented chassis system that preforms well and feels great.
* Public facing support system to provide easy setup and use

### Long-Term:
* As accurate as possible approximation of real world physics and dynamics.
* Extreme modularity supporting anything from bikes to 8 axle heavy equipment.
