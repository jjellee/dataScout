---
ticker: QNT
company: ""
title: "QNT 30th Annual UBS Global Technology and AI Conference Earnings Call Transcript"
published: 2026-12-02
quarter: "FY 2026"
event_id: 821824
source: stockanalysis
source_url: https://stockanalysis.com/stocks/qnt/transcripts/821824-30th-annual-ubs-global-technology-and-ai-conference/
audio_url: https://files.quartr.com/audio-files/d477b77810f842882d53a21fca6cba2f-2026-12-02-15-07-28.mpeg?ref=U0E=
---

# QNT — 30th Annual UBS Global Technology and AI Conference (2026-12-02)

## 전문

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

To my far left, the CFO, Nitesh Sharan. I should have mentioned, I'm David Vogt. I'm the Hardware Networking Optical Quantum Analyst here. We're going to talk for 30 minutes about Quantinuum's business, the industry. I know just from my conversation with investors over the last two to three days, interest in the quantum industry, and particularly Quantinuum and other companies, has dramatically increased over the last 6 - 12 months, which is incredibly encouraging. Why don't we start there and say, look, Raj, Quantinuum is a fairly recent IPO. Maybe let's just talk about Quantinuum's business, your technology focus, your background, and kind of what sets you up today from a quantum perspective, from your background, to lead Quantinuum, and kind of where do you see Quantinuum going? Then we'll talk about technology and sort of the competitive landscape.

**Raj Hazra**  
*CEO and President / Quantinuum*

Thanks, David, and good morning, everybody here. At Quantinuum, we build what we call quantum -as- a- service, and we offer it through a full-stack offering. What does full-stack mean? We've got the world's best hardware. That is a means to an end. It's an important means, but it's not the end. Then we've got the software and developer stack, and then most importantly, the applications that create value for our customers, all working together on a co-optimized manner. That's our business.

Our technology focus is a particular way of building quantum computers using trapped ions. They have the highest fidelities, which means you can build fault-tolerant quantum computers quicker than any other modality. We've demonstrated logical error rates, or what we would call accuracy levels, that two years ago people thought were mid-2030s, 10 to the power minus six, five errors in a million parts.

Now, these computers can do very serious computations at the level of accuracy where the user's no longer left wondering, "Am I getting noise or am I getting real signal out of the machines?" I've been in compute for about 30 years, semiconductors for 30 years. Looked at various generations and played a role in various generations of compute revolutions. I remember the days of single-core CPUs, going to multi-core CPUs, going to accelerators plus CPUs, and then, of course, the whole memory subsystem since then. Two things have always stood out as beacons to keep in mind when you have a new form of compute come in. The first is you must have enough performance and a value proposition for someone to consider moving over or adopting this technology. The second is you must make it easy to use.

If you look at GPGPUs, 2010, we looked at those machines and the world said, "Man, we're used to millions of x86 CPUs, well-established developer platforms, companies offering tools and development environments, libraries for various functions. What the hell do we do with this?" Right? Yet, for those that figured it out initially, that gave 30x, 100x performance per watt gains. And the companies like NVIDIA put out a real focus on developer platforms and libraries. Second learning was, if you want to introduce a new form of compute, you just don't throw the hardware down. You actually focus on that full stack of capability. That's what we're doing at Quantinuum. We're building the best hardware in terms of reliable computation.

Number two is we're building the developer platform that is both a technological capability that developers, millions of developers will end up using, but it's also the basis of a business model which helps you monetize what you do. Maybe you just work on error correction. Maybe you work on a certain set of biology libraries. What is the vehicle? What is the marketplace? That's our Nexus platform on top of our trapped-ion hardware. That's why we're very excited, because the technology has moved from, "Will this ever work?" to "How quickly can we make it work at scale?" Science challenges given way to engineering challenges, and now it's about applications, commercial growth, and scaling this out in the form that it's supposed to be.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Great. No, that's a great overview. To follow- up to your point about your semiconductor background, the trapped-ion focus of Quantinuum, I think a lot of investors that we talk to are focused on companies that are doing not just trapped-ion technology, but different modalities. Can you share with us what you think investors should focus on in terms of the technical progress, the different modalities? Obviously, we've got superconducting, we've got spin, we've got photonics. I think for a lot of investors who are maybe relatively newer to quantum, it's a little bit challenging to understand where the market is heading. How would you define where the market is heading? What are the key metrics that investors should focus on? Is it physical qubits, logical qubits, error correction rates?

Walk through some of the high-level sort of signposts that people should be focused on.

**Raj Hazra**  
*CEO and President / Quantinuum*

Sure. I think I'll say this only half-jokingly, but I think we in the industry have muddied the waters and made it more complex. The answer is really much simpler. Investors should focus on what customers care about, because customers are going to drive the value from this technology, and the industry will grow. Customers care about two simple things. Give me more and more compute that is more and more reliable as I get to bigger levels of compute. Increase the accuracy of the machines as you increase the scale of these machines, and be very efficient on scaling so you don't have massive machines to give you a certain amount of computation.

We kind of see that parallel in the AI space today, where to get more performance, yes, you can clearly get more performance, but that's footprint growth and energy consumption growth.

Bend that curve, but also increase accuracy so you can actually do the applications that classical computing will never be able to do, like model a molecule, model protein folding, model quantum phenomena that's things like rust, right? People are trying to understand why pipes rust, gas pipelines rust. There are lots of industrial applications, new energy sources, to be able to do this. The things that matter is how many logical qubits you have, what is your logical error rate for that level of accuracy, and then third is, what is your logical to physical overhead? Because that tells someone your technology trend, whether it's superconducting, neutral atoms, photonic, what is the scalability, right?

If you can only, let's say, today do 10 logical qubits, but you need 10,000 physical qubits, and then you have to sit and wonder, but if you need 500 logical qubits, how massive is that system going to be? Versus 10 logical qubits or 48 logical qubits from 98 physical qubits, that's a 2:1 ratio. Okay, now we're talking manageable-sized systems. That's what you care about, is how much computation, how accurate is that computation, and how scalable is that architecture?

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Got it.

**Nitesh Sharan**  
*CFO / Quantinuum*

Wanted to just, David, really quickly to add, just for context for folks, one of the pioneers in quantum computing commented that nature is not classical, and that's sort of the premise of why are we even talking about quantum, is because we've known for decades that there are limitations on classical infrastructure. Before you even go to modalities, you can kind of see how the classical infrastructure is getting stretched. That's why we're talking about these massive data centers, city-sized data centers. We're talking about sending data centers to space or in the ocean. It's because it's just not manageable. Quantum is the breakthrough, and then within that, as Raj articulated, trapped ion has significant advantages that we're helping spearhead.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Yeah, and so, to Raj's point, though, Nitesh, when you think about how the industry has sort of made it a little bit more difficult, I won't say muddies the waters, but I'll leave that to you. Where do you think, though, in the near term, because we've talked about quantum from a scientific experiment perspective, I think it's now more of an engineering challenge than science.

**Raj Hazra**  
*CEO and President / Quantinuum*

For us.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

For you, and it's always been kind of a five-year story. It's coming in five years, it's coming in five years. Maybe when you look at sort of your development of a technology perspective, the commercialization, what customers want, where are you seeing the most interest from an industry vertical perspective, a commercialization perspective? Like, what are customers telling you, sort of potential use cases? You mentioned why do pipes rust, but a little bit more granular.

**Raj Hazra**  
*CEO and President / Quantinuum*

Sure.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Color would be helpful.

**Raj Hazra**  
*CEO and President / Quantinuum*

Let me unpack that question, because you had a couple of things going. Three years ago, we had a roadmap. If you go back and say it was brilliant marketing, but we called the machines H1, H2, H3, H4, H5. Can you guess the next one?

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Exactly. Apollo?

**Raj Hazra**  
*CEO and President / Quantinuum*

No, no, it was H6.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

I'm kidding.

**Raj Hazra**  
*CEO and President / Quantinuum*

You flunked. Where we are today is that 2035 future of fully fault-tolerant, for us, has moved into 28, 29, because we have been able to demonstrate the recipe. 10 to the power three nines, if you think about it is 99.9% accuracy, was holy grail. I mean, you can go search on the internet and people will say that is the holy grail. That was 2022, 2023. We are now at the doorstep of 10 to the power minus six and accelerating the error correction, because of architectural discoveries we made.

Fully fault-tolerant quantum computing is now not a if or maybe in the mid-2030s. It is our Apollo machine in 2029. The point of it is, what do people do with it? All this obsession about how you build a machine or how you build this capability is secondary to what will people do with it?

Helios, Sol, Apollo, what is the customer journey and the value creation through that? With Apollo, we are looking at two fundamental classes of computational problems that is very, very hard, if not impossible, for classical computers. One of them, the two areas, one is simulation of phenomena. I am not talking about bridges and buildings, or partial differential equations. This is how molecules interact, right? Chemistry, life sciences, pharma. These are some amazing opportunities where today you are not doing them or you are brute forcing them, right? Just let us throw more compute at it and hopefully we will get a more accurate solution. The second is optimization. Simulation is one task, and that is a huge task. I mean, we today live in a world of digital twins.

That is how everything from human beings to AI try to understand what laws govern the behavior of things, whether they are buildings, whether they are financial systems, whether they are molecules interacting. The other is optimization of very large data. Those are the two we are seeing. We are seeing quite a bit of interest in some what we would call canonical business problems in pharma, in materials, new material creation. I will give you a couple of quick examples. Battery technology, right? The holy grail of battery technology in the next generation is, how do you get the catalyst to be more effective, that it produce more energy for the least amount of cost? That actually means coming up with understanding how nature actually does catalysis and coming up with synthetic materials that mimic nature.

You cannot do that on a classical computer because you have to simulate nature accurately. That is one class. We are looking at novel materials that are going to deliver drugs into your body in a very controlled manner. Think of it as today is capsules. You are kind of leaving it up to your system to dissolve the wax, and hopefully it is long-lasting. This is therapies for significant chronic diseases where you can put the, in a particular material, synthetic material that you have created, put the medicine, take it in, and then with external stimulus, like ultraviolet light, actually have a very controlled release of the medicine without having the rest of your body absorb it. Very practical problem. Everybody here has a medicine cabinet.

You go to your medicine cabinet tonight and look at the expiration date, and you go, "Man, I've got to throw my Tylenol out, right, and buy new ones." Well, how do you know? Maybe it still works, and probably does, right? It's a very conservative approach to putting out. It' s an $11 billion-a-year annual waste of material that has already been made into drugs that you have to throw away. How do you understand the chemistry of degradation of the active agent in that drug so that you can actually preserve the drug for longer under different conditions? In Alaska or Saudi Arabia, the drug behaves differently. It is those kinds of things that are both new capability and as well as optimization.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Right.

**Raj Hazra**  
*CEO and President / Quantinuum*

Of what we are already doing that quantum enables, particularly when you use that alongside AI. AI, I called your lab assistant on steroids, right? It is intelligent automation, and it gets more intelligent. What makes it more intelligent is the tools it has to train itself, and that is what quantum is for these kinds of applications.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

That is incredibly helpful. When you think about simulation and optimization, can we talk about how we get there? You talked about 2029 Apollo fault-tolerant earlier than maybe people might have originally expected. Can we talk about where you are today? Helios, you've achieved some pretty interesting metrics. I think, 99.9995%, am I not mistaken?

**Raj Hazra**  
*CEO and President / Quantinuum*

Easier to say five errors per million operations.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Right, five per million. Can we talk about the roadmap from a portfolio of technology assets to get to that fault-tolerant Apollo? Where we are today with Helios, what are the advantages of Helios versus maybe H1 and H2, and what does that lead into your as-a-service offering that I think you're going to launch next year in Sol? Help us walk through the roadmap.

**Raj Hazra**  
*CEO and President / Quantinuum*

Yes, and I want to make sure, I'll answer your question, but I want to make sure we don't just keep focused on hardware, because as a platform guy.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Of course.

**Raj Hazra**  
*CEO and President / Quantinuum*

That entire capability is served through the full -stack. For us, the trapped-ion hardware, every machine, H1, H2, Helios, Sol, is actually de-risking the path to Apollo. Apollo is a two-dimensional trapped-ion. Think of it like a city block where the ions move around. You don't get to that in one shot and achieve these high fidelities. How do ions turn corners? How do they pass each other? All of that has been proven. Helios today is 98 physical qubits with 48 logical qubits. The better your physical qubits are, the lower that ratio. Google's, for instance, that ratio is 100 :1 in the Willow paper. For us, the path to building Apollo has been de-risked to the extent that with Helios, we have the recipe, both at the hardware level as well as the error correction level.

We have features like all-to-all connectivity. Things like superconducting don't have all-to-all connectivity. What does all-to-all connectivity mean? It means any qubit can talk to any qubit. With superconducting, the qubits are in place, so you can't. So you have to do strange things like lattice surgery that takes more time, introduces more error itself. So we have some basic advantages of trapped ion. They're all identical. Our architecture allows us to do these things like all-to-all connect. And now, Sol is the first two-dimensional trap, and we're bringing the machine out in 2027. Apollo is a larger version of Sol. The following version is tiling of Apollos in a package. So that's why we talk about it as an engineering path versus how do you cool ions? Some of the big science challenges have been done.

On top of that, we are building this Nexus layer that we call it, that has the ability I mean, if I gave you Apollo and you'd say, "What would I do with it?" You'd say, "Okay, I have an application, and I'm trying to understand the chemistry of this." Well, where's my toolkit? Where's my chemistry toolkit, right? How do I actually do logical encoding? How do I actually use error correction with my algorithm? I'm an alchemist, right? I'm not thinking about error correction. That's some stupid stuff in your hardware, right? How do I get correct for that?

Well, you got to create a platform where you give it in a library form, and you can say, "For this application, use this library of error correction." So building that infrastructure is absolutely necessary, and we just announced a Nexus roadmap that says here of Helios capabilities, Sol capabilities, and Apollo capabilities. So when Apollo comes, if you are a user or a developer, you're looking at a complete capability versus, "I got the hardware. Where do I get software from?"

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Right.

**Raj Hazra**  
*CEO and President / Quantinuum*

"Where do I get libraries from?"

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

It sounds like Nexus is going to be backwards compatible to every iteration of hardware. How will Nexus and your other developer tools be interoperable with sort of other standards in the industry, right? There is obviously a lot of different sort of software-focused companies in the quantum industry coming at it a little bit differently. You have CUDA-Q, Qiskit, PennyLane, a whole bunch of other products out there. How should investors think about the Nexus, where Nexus sits within that nexus of software.

**Raj Hazra**  
*CEO and President / Quantinuum*

Yes.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Ecosystem?

**Raj Hazra**  
*CEO and President / Quantinuum*

Great question. From day one, what we decide, just like we have a visceral focus on customers for use cases, we have had a visceral focus for the developers. And who is the developer persona? The developer persona is one that doesn't want to understand or doesn't shouldn't have to understand the innards of a quantum computer. They program in high-level programming languages, with loops and if-then-elses and everything else that we are used to. Giving a stack that has that entire capability is what Nexus is. That does not mean we have created a walled garden and it is like, "Dude, if you started coding in CUDA-Q, you are dead".

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Right.

**Raj Hazra**  
*CEO and President / Quantinuum*

We have pathways where we work very closely with NVIDIA, as well with IBM, to have common representation, so you can come in through a CUDA-Q path and then execute on our hardware. You may not have some of the advanced features that we support, but at least it gives you an entryway. Particularly in a model where you are doing hybrid computation, you are using the quantum computer and classical computer, this gives us an amazing reach. Otherwise, you are taking millions of developers on the AI side and putting them to the problem of, "How am I going to use this? Because all my other code lives here." Now it is a simple extension through this compatibility with CUDA-Q.

We were the first to actually drive a CUDA-Q-compatible solution, and since then, we work very closely with NVIDIA and continue today to ensure that future generations of not just CUDA-Q, but NVQLink, for instance, and the logical compilation architecture are compatible. That is not saying we are using those, because we want to expose the best.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Right.

**Raj Hazra**  
*CEO and President / Quantinuum*

Of our hardware. But at least you have an entryway, and then you get a reasonable performance on our machine.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Got it.

**Nitesh Sharan**  
*CFO / Quantinuum*

One of the other significant advantages of our pathway in terms of the compatibility and graduation, even on the hardware generations, because we have customers that are working with us each generation, and they're committing to us multiple generations of systems because they know what can get unlocked. You can do the computation on a use case base and say, "I can do this now, I can do this next generation," and so forth. And that's allowed us to sort of have entrenchment that's been an advantage.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

I've got a ton of questions, but I want to spend some time on commercialization. I think we're in this to generate revenue and profits. So obviously, we get a lot of questions about what are the proper metrics to look at from a Quantinuum perspective to kind of gauge the customer readiness, the commercialization opportunities. I know, Raj, you mentioned in your prepared comments, Quantinuum is as -a -service solution. So, just maybe to level set, right now, there are system sales, but over time, it sounds like the model is going to be revenue generated in sort of an as-a-service data center type relationship. Can we talk about, maybe Raj, can we talk about, or maybe Nitesh, kind of early signs of commercialization? What are the key metrics, bookings, pipeline?

How should we think about how that builds and stacks as we move to each iteration of different hardware platform and software integration?

**Nitesh Sharan**  
*CFO / Quantinuum*

I could start. First, I think it's important in the way we're focused is the size of the prize, because each generation of these systems, when we talk about logical qubits going from roughly 50 to 100 to 100, I mean, these are exponential growth. We know the value of Apollo is going to be multiples of what the value of Sol is, what the value of Helios is. We keep our eye on the prize, and we make sure we have that entrenchment, and we're providing the tools. Even today, and we've talked about this in our last earnings call, we are seeing commercial growth across both sovereign partners, national labs, universities, and enterprises. In the enterprise space, it's the sort of pinnacle of players in each industry, the top-tier financial services companies, the top-tier logistics operators, materials, chemical, pharmaceuticals.

It entrenches us with the leaders that help us build the algorithms that are extending us. In the most recent quarter, we talked about year- to- date, we're over $100 million of bookings. These are a range. We provide a choice to customers, whether we want to deploy an on-prem system, like the partnership with Oracle we announced, that we're going to deploy our latest generation Helios system to their AI HPC data center environment here in the U.S. We provide cloud access to a number of enterprises, and we have growing number that will provide on-prem cloud developer tools, as Raj articulated, and then applications as well. For example, we have a chemistry-specific application called InQuanto, and those are things that chemistry customers will utilize. That full -stack is what we're offering, and usually we're selling a full solution.

You can access it via cloud on a ratable recurring basis, or you can get it on-prem. We can deploy it as a system sale, or sometimes we have sovereign partners internationally where there's different economics. All of it is basically step one on a journey. We announced this last quarter with the large financial services company, the largest cloud contract we've ever put in place, and that was a multi-generational contract. Their pathway not only from current systems, but into future systems. We can provide it all those ways.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Great. You just mentioned bookings, and I think a lot of investors are trying to look for financial signposts, milestones, and you mentioned, I think last quarter when you guys reported, bookings are north of $100 million, $120 million, I think. Excuse me. When you think about sort of building revenue, building profit, I think a key part of the IPO process was the thesis that you're raising capital today, and you should be effectively fully funded from a roadmap perspective until you turn free cash flow positive. Maybe can we kind of talk through that? Like, where are we in that journey?

**Nitesh Sharan**  
*CFO / Quantinuum*

Yeah.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

How do we think about you inflecting from a not only revenue perspective, but a profitability perspective, then ultimately free cash flow?

**Nitesh Sharan**  
*CFO / Quantinuum*

Yeah.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

From a sustainability perspective?

**Nitesh Sharan**  
*CFO / Quantinuum*

Everything we went through in the IPO journey is only what we said, if not better. Number one is, I said each system in computational capacity goes up meaningfully, and so therefore the value of the systems are significant each generation. If you think of the Sol system, 100 logical qubits, 10 to the minus five error rate, or Apollo, even greater, those systems don't exist in the world today. And if you think of the value of the most powerful computers today, El Capitan, Frontier, what SpaceX has, what Google and Anthropic are paying in terms of the insatiable demand for compute, you're talking system values that are hundreds of millions of dollars, high hundreds of millions of dollars. That's kind of what we're building towards.

Again, eye on the prize when you get to fully fault-tolerant late this decade, we do believe we're talking billions of dollars of opportunity for us. The industry, and there's a bunch of independent research on this, talk about $10 billion end-user value in 2030, growing to hundreds of billions, if not a trillion dollars by the end of that decade. We believe as a first mover with established commercial relationships and trenching our position, we should capture a meaningful share of that. The capital we raise and the investments we're putting in today are more than sufficient to cover the pathway to break even. We communicated that by the end of the decade, sort of that fully fault-tolerant era is when we would get to break even and we'd start to generate significant cash flow.

For us, these systems we're printing in the last recent quarter, north of 70% gross margin. These are high-value systems. We know competition is great. We believe at scale these things can be very healthy gross margins. On an EBIT basis, we are investing in multiple generations on our R&D footprint, which is the biggest part of our cost, but that leverages really well as we go forward. Even the go-to-market motion, as we're using indirect channel partners like the CSPs, or we're going directly through both sovereign go-to-market motion and direct to enterprise. These are all scalable investments that we're making today that will.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

I want to come back, because I skipped over it before because I wanted to talk about software. But Raj, one of the themes over the last two to three days here is CapEx, supply chain, manufacturing. I know obviously from your background and Quantinuum's focus, your supply chain manufacturing is a little bit different than some of the other modalities that people are pursuing.

Can we talk through where you are today in terms of how you think your supply chain is capable and provisioned effectively for this roadmap from a hardware perspective? I know it's not a hardware-only story, but I think a lot of investors are generally worried about, is there going to be a shortage of optics, or is there going to be a shortage of, not in your case, but in cryogenic capabilities? Just maybe can you kind of walk through.

**Raj Hazra**  
*CEO and President / Quantinuum*

Sure. Let's start with.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Where manufacturing is?

**Raj Hazra**  
*CEO and President / Quantinuum*

We have a very high leverage on the existing semiconductor chain, right? Because trapped ions are fundamentally built in foundries. It is not like we had to build an entirely new superconducting foundry like Anderon is to serve that modality. Today, we have very deliberately created the mechanisms to have multiple sources at the trap level, right? Honeywell, Infineon, and GlobalFoundries. In particular, the recent CHIPS R&D award of $100 million to us, and then the award to GlobalFoundries was actually to ensure for trapped ion, we were the only company selected in the CHIPS R&D award, was to ensure that we had that portion of the supply chain onshore as well as further diversified beyond Honeywell and Infineon, and of course, there is SkyWater as well.

Second is, as you mentioned, all the critical ingredients around optics, and particularly as we look forward, integrated optics as these machines get to higher scale, cryogenic ASICs, we have what we call, we pay as much attention to building the first serial number one of Apollo as I do to how do we build serial number 15 or 50 of Apollo within the first two years.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Okay.

**Raj Hazra**  
*CEO and President / Quantinuum*

It is not just about availability of capability for which we work closely with the supply chain partners, in some cases actually license IP to them. We have a company in the optic photonics, I would say integrated optics area, that is critical for us not to build just one machine, but build multiple copies of Apollo with automated robotic manufacturing of PICs. We have invested in IP that we have sub-licensed to them. We are actually taking a role in not just saying who is out there that can supply us, we are building a supply chain ecosystem. The third part of this is manufacturing scale, right? Now you have a supply chain that has the capability and the capacity. How do you build, right?

Most companies, if you walk in today, you'd see a lovely environment where they're building their pride and joy, the next generation system. We worry about systems. Our Quanta relationship, for instance, is one example where we have partnered with someone who understands volume and scale, and can help us get that parallel capacity to build multiple machines. This has been as big a focus as the technology itself from day one.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Got it. Maybe just in the quick 30 seconds that we have left, what's the most underappreciated aspect of Quantinuum's roadmap since you've gone public that you think is maybe not truly appreciated by investors at this point in sort of the technology cycle?

**Raj Hazra**  
*CEO and President / Quantinuum*

I think very quickly, I'll just say it's how de-risked it is. I just think when you look at a Quantinuum trapped-ion system versus anything else out there, for the performance that's being promised in 2028, 2029, who carries what amount of risk? We are the most de-risked because we've demonstrated the recipe all the way through up to this point, while others are like, "We will be there, but what's the evidence?" And I think that level of de-risking also de-risks the commercial value creation. That is a fundamental point that I'm on the road all the time talking about. I'm just not saying, like the others, there's going to be a fully fault-tolerant quantum computer. Here's why I'm saying it's going to be in 2028 and we'll hit those metrics.

**David Vogt**  
*Hardware Networking Optical Quantum Analyst / UBS*

Great. All right, I think we are out of time. Thank you everyone for joining. Thank you, Raj. Thank you, Nitesh.

**Raj Hazra**  
*CEO and President / Quantinuum*

Thanks, David.

**Nitesh Sharan**  
*CFO / Quantinuum*

Thank you.

**Raj Hazra**  
*CEO and President / Quantinuum*

Thank you all.
