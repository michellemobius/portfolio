---
layout: project
title: "MAE 4300 - Engineering Ethics"
description: Ethics
technologies: [Git]
image: /assets/images/boeing.png
order: 1
---

Throughout this semester, we explored the ethical decisions that stemmed from two fatal crashes of the Boeing 737 MAX. The first crash happened near Jakarta, Indonesia (Lion Air Flight 610), and the second happened near Addis Ababa, Ethiopia (Ethiopian Airlines Flight 302). Both crashes were a result of the MCAS software that was hardcoded into the plane, which none of the pilots really knew about. The software was added to fix a pitch-up issue that occurs when the plane is flying at a high angle of attack. However, the software was not properly tested under faulty sensor conditions. The crashes and the deaths that resulted from them are a terrible tragedy, but there is no single root cause or person to blame for the accidents.

For context, Boeing was competing against Airbus to design, manufacture, and deploy their newest aircraft first. However, this should not have meant putting innocent lives at risk. Every time an engineer designs something, they need to have the end user in mind. In the case of an aircraft, this is not just the airlines, but also the millions of people who will board the plane.

When a company launches a new product, especially in aviation, they have to work with the FAA and other stakeholders such as airlines, pilots, and passengers to make sure the plane is actually safe and meets all the rules before it can fly. While pilots at Boeing run simulations to examine different aircraft failures and how to handle them, that process only works if everyone has the full picture.

One big issue with the Boeing 737 MAX was the lack of documentation about the software. Early in the certification process, Boeing downplayed MCAS as a minor modification to an existing flight control system, mentioning it in only two lines out of 482 slides during a 2012 technical briefing with the FAA (DOT OIG, 2020, pp. 14-15). Later, in March 2016, Boeing made major changes to MCAS that allowed it to activate at much slower airspeeds and push the nose down more than four times as far, increasing its range from 0.55 degrees to 2.5 degrees. They did not submit those internal revision documents to FAA certification engineers (DOT OIG, 2020, pp. 20–21). On that same day, Boeing also got verbal approval from the FAA to remove all references to MCAS from the Flight Crew Operations Manual and pilot training tables, arguing that the system would be invisible to pilots (DOT OIG, 2020, p. 21). This meant that key FAA engineers and commercial pilots never had a full picture of how the software worked or how it interacted with other aircraft systems until after the Lion Air crash (DOT OIG, 2020, pp. 32–33).

This lack of transparency in communication is unethical. As an engineer, one has the responsibility to uphold their own moral compass as well as the ASME Code of Ethics. The ASME code makes it clear that public safety has to come first and that engineers need to be honest in their technical reporting. Downplaying MCAS and leaving major software changes out of the documentation just to avoid expensive simulator training went directly against those standards. Even with intense pressure from management to hit deadlines and keep costs low, an engineer's main priority still has to be the safety of the people who rely on what they build.

I think these ethical issues are becoming even more important now with the rise of AI in engineering applications. AI is a very powerful tool we can use for automating tasks and thinking of new ideas, but there are safety concerns, decision-making concerns (especially when it comes to prioritizing empathy), and over-reliance where people are no longer critically thinking. Many AI models also act like a "black box," which makes it hard to see how they reach a decision or who is responsible when something fails (Huang et al., 2023). Just like with the 737 MAX, engineers cannot let automated tools replace human judgment and oversight.

This class has made me think a lot about how I want to show up as an engineer in my future jobs. I never want to put anyone's safety at risk, and I want to prioritize making designs that make the world a better place. Moving forward, that means being willing to speak up when something does not seem right, even when there is pressure to hit tight deadlines or cut costs. It also means taking the time to thoroughly test systems, document changes clearly, and keep thinking critically rather than blindly trusting software or AI. I want to make sure I am doing my best to take ownership and think about my impact with everything I build.

References:

Huang, C., Zhang, Z., Mao, B., and Yao, X. (2023). An overview of artificial intelligence ethics. IEEE Transactions on Artificial Intelligence, 4(4), 799–819. https://doi.org/10.1109/TAI.2022.3194503

U.S. Department of Transportation, Office of Inspector General (DOT OIG). (2020, June 29). Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident (Report No. AV2020037)