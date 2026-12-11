---
layout: project
title: Analysis of the Boeing 737 MAX Tragedy
description: MAE4300 Engineers & Society Final Report
image: /assets/images/Boeing737MAX.png
---

## Introduction
The Boeing 737 MAX crashes killed 346 people in two accidents, Lion Air Flight 610 in October 2018 and Ethiopian Airlines Flight 302 in March 2019. Both were tied to MCAS, a flight control software system that most pilots did not know existed. It is tempting to treat this as one bad piece of software, but the case is bigger than that. It involves design decisions, a certification process that relied heavily on the company being certified, and engineers who had to choose between loyalty to their employer and the safety of the public. This essay recaps what happened and then analyzes it with the Luegenbiehl framework and ASME's canons. 

## Technical Background: What MCAS Was and Why It Existed
Boeing's testing and analysis during preliminary design showed that the larger LEAP-1B engines and their nacelle changes produced a nose-up pitching moment when the plane was flying at high angle of attack and mid Mach numbers. MCAS was added to counter this. It became active during manual flight, with the autopilot off and the flaps fully retracted, once the AOA passed a threshold based on Mach number. If the pilots used the stabilizer trim switches and the high AOA persisted, MCAS would command another stabilizer trim input after five seconds.

# Several design choices made the system fatal:
- MCAS lived in both flight control computers, but each computer received data from only its own AOA sensor, and the system alternated between them. One faulty sensor could therefore trigger it with no redundancy to check it.
- Boeing expanded MCAS to work at much slower airspeeds, and it increased the max stabilizer movement by more than 4x the original authority.
- Engineers and test pilots knew MCAS could activate more than once. They decided this would be no worse than a single activation because pilots would recognize the downward movement of the nose and counteract it. 

The last decision is the key one. It is an assumption about human behavior that was built into the design, and it was never truly tested. 

## The Facts That Matter
# Individual Facts
The individual facts show how personal decisions affected the larger system. An FAA engineer who reviewed the system safety said he was not aware of the increased MCAS range on the horizontal stabilizer when he recommended approving Boeing's delegation request. An authorized representative working on the FAA's behalf also agreed with portraying MCAS as a modification and not a new function. That framing mattered because a "modification" got less scrutiny, and it also helped keep pilot training minimal. 

# Organizational Facts
Boeing's program goal was the keep a common type rating for the aircraft so pilots would not need additional training. That goal shaped what engineers were allowed to consider. The same engineer could work for the company on a design and then approve that same design as a member of the FAA's Organization Designation Authorization unit. The FAA also relied heavily on the information Boeing gave it in the early stages of certification, and some revised documents were not required certification deliverables, so Boeing never submitted them to the FAA for review. Boeing also advised that the same pilot-response assumptions were used across all of its models when performing functional hazard assessments of flight control systems.

These facts explain causation and not just description. The company wanted to avoid training, the regulator depended on the company's own information, and engineers sometimes sat on both sides of the approval. When those conditions combine, a safety-critical system can pass without anyone looking at it as a whole.

# Missing Facts and Reasonable Assumptions
A lot is still unknown, so I made assumptions based on the evidence. For example, I don not know exactly when the FAA made its decisions within the larger decision-making timeline. It is reasonable to assume the decisions were made quickly because of the intense competition with Airbus, which would have left other engineers little time to think about them. I also do not know whether the AOA sensor was tested together with MCAS. Since MCAS took input from only one sensor with no redundancy, it is reasonable to assume that integration and testing was limited. Another unknown is whether engineers doubted the need for MCAS before designing it. Little testing was done and concerns were raised after implementation, so it is reasonable to assume some engineers had doubts early on.

## Ethical Analysis
I narrowed my focus to three issues. Each uses a different lens, and each connects to ASME's canons. 

# Issue 1: Reporting Discrepancies Despite Business Deadlines
Should engineers report discrepancies or ambiguities in a report, even if it might affect business deadlines?

This issue is important because Boeing was under intense competition with Airbus, and engineers raising concerns could have delayed deadlines and put Boeing further behind. It is more significant than the others because engineers have an obligation to their company but also to the safety of the public. Sometimes the risks are not worth the prestige of a company.

The primary stakeholders are airline passengers, pilots, and Boeing engineers. The secondary stakeholders are Boeing shareholders and the families of crash victims. The decision-makers are any Boeing engineers involved, especially senior engineers.

Canon 4 and Canon 7 conflict here. Engineers owe something to the company and customers they serve, but they also have to do the right thing even if it puts the company at risk of legal action. I decided Canon 7 takes precedence, because engineers must take safety and honesty into account, which may mean acting when something seems unsafe or morally wrong. 