---
ticker: QNT
company: ""
title: "QNT Investor update Transcript"
published: 2026-12-10
quarter: ""
event_id: None
source: stockanalysis
source_url: https://stockanalysis.com/stocks/qnt/transcripts/834990-investor-update/
audio_url: https://files.quartr.com/audio-files/adb2c71160a2c54270831fc27b4ae867-2026-12-14-12-40-44.mpeg?ref=U0E=
---

# QNT — Investor update (2026-12-10)

## 전문

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Welcome, everyone. I am going to give it a couple more seconds for people to join. The numbers are moving, and once it has moved a little more, I will get started. I guess we are good enough. Might as well. Those that are late will just have to play catch-up or ask for a replay or a transcript. For those who don't know me, I am Mark Moerdler. I cover global software at Bernstein. I am joined here by my compatriot and friend, Peter Weed, who covers mid-cap and cyber. I am extremely pleased to have the team from Quantinuum. I have known many of these people for many, many years. We have Raj Hazra, who is the President and CEO of the firm, and Nitesh Sharan, the Chief Financial Officer.

Nitesh, I am sure we will get some questions going at you, but we are going to start squarely on the technology side, even though I know, Nitesh, you can answer them. I have heard you do that in the past. To try to start the conversation on the whole question of the RSA key, the potentiality of it being broken, and the whole play of quantum within that space. Maybe I will start at a high level. Raj, can you explain for those with less knowledge about quantum computing, what is the advantage of quantum over traditional compute? Then we will go on to what that means in a specific question.

**Raj Hazra**  
*CEO, President / Quantinuum*

Sure. Thanks, Mark, for having us, and good morning and good afternoon or good evening, wherever you are in the world. Thanks for having us. It's always a pleasure, particularly at a time like this when there is a lot of buzz on various terms like AI and PQC and elliptic curves, and it's probably a great opportunity for us to sit down and really kind of walk through where things really stand. Thanks for that question. Look, quantum computing is a new form of computing or a new way to compute that's essentially, for certain classes of problems, extremely efficient and fast. Efficient in use of power, energy, space, and extremely fast in terms of getting the solution in per unit time. How does it do that? When we say a new form of computing, it isn't like it's a new chip with a new architecture.

It really goes down to the basics of what digital computing is built on today. Very simply put, today's digital computers understand two states, zero and one. All the information is represented in each bit. As the number of bits grow, your computational power grows, and through parallelism of computing on multiple bits at the same time, your computational performance grows. Qubits, or quantum bits, carry not two pieces of information, but multiple points of information in one go. You already have data parallelism built in. Secondly, using some properties of quantum mechanics, you can actually link these qubits together, called entanglement. The first part is called superposition. You have entanglement that allows you to more efficiently process multiple data pieces at the same time.

Third, which is a unique property of quantum processing, is even though you now have the basis of doing a lot more things parallel, with superposition you have more data to work on parallelly, with entanglement you can work on parallelism at unprecedented levels, you are still not going through the overhead of trying everything. Interference, which is the third property, then says as the program is moving forward, it continues to promote the right answers and demote what's likely to be wrong answers, and therefore gets you the answer using far less whatever resources are important to you, time, energy. That is the promise of what quantum computers can do, particularly in problems ranging from where you have to try a lot of options before you think what is the right answer.

Today is parallel computers essentially scale out and try all of the answers before deciding which is the best one. Quantum computers don't have to scale out with the size of the problem. They simply are more efficient because they promote the right answer while demoting the wrong ones that are then not computed on.

**Peter Weed**  
*Senior Analyst / Bernstein*

By the way, it might be helpful to share some kind of examples in the real world of these kind of almost MapReduce type situations that we try to solve today that will likely be much more effective in the future.

**Raj Hazra**  
*CEO, President / Quantinuum*

I mean, there is a standard problem. I mean, it's the underlying Thanks, Peter, for that. Underlying search, right? You are going through a maze. I mean, when I say a maze, it's a maze. Sounds like a Halloween maze, but that is the underpinning of whether it's MapReduce or basically looking for optimization of large data sets, trying to find the maxima and minima of certain things, which is the underpinning of a large number of problems, or even looking in areas of chemistry, for instance, and trying to decide amongst a large set of choices which is the right one, right? It has tremendous applications, not just in one or two algorithms or one or two marketplaces, but what it does is, think of the maze problem.

If you're asked to go through a maze from point A to point B and there are N paths through it, today's classical computers say, "Oh, thank God for parallelism. I'm going to try all the paths in parallel. Some won't run, some will." And at the end, I'll decide what is the best path or shortest path to the end, if there's more than one path. Quantum computers start the maze and go, "I'm not going to go down all paths, because through interference, I will only continue to progress down the path that has the best solution against the constraints." And so that's why you can see, with classical computing, as the maze size grows, you just have to have more and more parallel computers.

On quantum computing, as the maze size grows, superposition, entanglement, and interference will give you a far more efficient answer without scaling to the size of the problem. And that is the promise, whether it's in the field of chemistry, whether it's in the field of optimization, whether it's simulating new materials, wherever the computer is trying to maximize an outcome from a large number of choices, that is where quantum computing wins.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Makes a lot of sense. Let's step in the direction of where we reason for the call, the urgency of it, and that is all of this recent news flow about the possibility of AI being able to break the traditional RSA key now. What's the problem, and why have we been talking about this in the quantum world for more than 10 years, at least from my personal experience, for 10 years? What's the underlying problem, the flaw, for lack of a better word, with the RSA key, and why is it not solvable today, and why will it be solvable or breakable using a quantum computer?

**Raj Hazra**  
*CEO, President / Quantinuum*

Great question. Today's RSA keys, or encryption, if you will, is based on mathematical techniques of either what's called discrete logarithms or elliptic curves. And if you don't want to understand what that is, that's great, but the fundamental underlying principle is, to break in, you have to do math that is so computationally intensive that there's no way you can do it. And the only way you can do it is actually get a key, and you don't have to do the math, right? The challenge is, when we say this is really hard for any kind of computer to do, therefore it is the insurance that you have against the break, no one really knows how hard it is, right? Hardware continues to improve, but more importantly, algorithms continue to improve.

Peter Shor came up with an algorithm that he said, "If you can implement this algorithm on a computer, you will be able to break elliptic curves and discrete logarithm-based algorithms." Now, that was a few years ago, but when you look at Shor's algorithm and you say, "What kind of computer I need?" Quantum computers turned out to be more feasible, even though in the future at breaking them than classical computers. Classical computer was like no hope in decades. Quantum computers could be someday fast enough to actually implement and break these techniques, according to Shor's algorithm. That's how quantum entered in. Quantum didn't come in as this implements the lock.

Quantum kind of rose to fame, if you will, or infamy, by saying, "Hey, that could be the first kind of quantum computer, because of its computational powers, that breaks this fundamental assumption that elliptic curves and discrete logarithmic methods are just too difficult to compute, and that assurance that therefore, if you don't have the key, you'll never be able to compute the key." Now, we lived with that, and quantum computers were getting better. We were driving some of that with more qubits and more reliability, and Shor's was coming in. You see some of the recent It started with 1+ million qubits, so even though there was an algorithm, it was not feasible in the decade or more.

Now people have said with the improvement of both the algorithm side as well as the quantum computers, it could be down to something like 11,000- 15,000 qubits, provided they were high enough fidelity. Some have said it could be 100,000 qubits, 50,000. What is the difference in these resource estimates is what they're assuming for the algorithm improvements and the capabilities of the hardware. It's all still theoretical, but no one is saying it's 1 million qubits and 2040-ish timeframe, so the world can sit steady. That's what started the PQC movement. Let's move the algorithms to a new form of mathematics called lattice theory, which will give us even more life, because it'll be even harder for even quantum computers to break, right? You kind of move that wall further out by changing your underlying mathematics.

We were all kind of nice and happy with that. There was obviously a lot of, including recent executive orders and things that said we need a PQC transition. A PQC transition is move away from RSA, elliptic curves, and go adopt this lattice-based method, which is really, really much harder to break by even quantum computers, and definitely so by classical computers. We were happy till about two weeks ago with this state of the world. Enter OpenAI and Anthropic and AI that said, "Hey, AI is actually maybe better than humans at trying out all the potential breaks to this mathematical technique." They both claim they have now algorithms that can, in polynomial time, break elliptic curves and discrete logarithms. Anthropic actually went and said some of these algorithms could even break the new PQC lattice theory problems.

The reason we don't panic and go out and take all our money out of our bank and do all of that stuff is because when you look at the algorithm, it's still polynomial time, but it needs a galactic-sized computer, even a galactic-sized quantum computer, right? It's massive quantum computer that we won't have, nobody will have over the next few years. What it did was it said, "My God, AI is powerful enough to change our view of our own security in existing mathematical techniques." Getting to the most robust way to encrypt, which is PQC still, no one knows algorithms stronger, better than PQC, is the right way to go. That's what you saw with the NSA advisory that said, "Man, we can't wait. We can't assume it'll be years before a computer shows up that can break RSA and elliptic curves.

We need to move to PQC now.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Extremely helpful. Very well articulated. Putting those algorithms not in a traditional compute world, but in a quantum world, what's the general belief of how far away that is before the RSA key, not the PQC, but the RSA key could potentially be broken?

**Raj Hazra**  
*CEO, President / Quantinuum*

Different estimates, right? Again, as I said, we started a few years ago with 1+ million qubits.

What has happened is over the last six months or so, companies like Logical, Oratomic, Google, who are looking at these algorithms, have started doing what's called resource estimates. It's not like they build computers to break any of it today, but what they've said is, using the algorithm and using some of the algorithm properties and optimizing the algorithm, how many qubits do we think, and most importantly, how much time on those qubits will it take to break an RSA key? There are different kind of estimates. It might take, if you have 13,000 neutral atom qubits with a certain amount of all-to-all connectivity and 10 to the power minus 10 or minus 12 logical error rate, it might take three months to break a key. Could it be done overnight? No. Then you'd need some insanely galactic-sized and performing quantum computer.

Others have made similar, 1 million qubits, maybe you get it in a month, less than a month of runtime. In this resource estimation space, people are assuming two things. One is how fast qubits will grow, and number two is how fast errors will come down so you can run very large, high rate error codes. Based on which of those assumptions comes out, one of these paths is going to be true. The one thing I can tell you, maybe neither of these will be true, but one thing is true is it's not going to be 1 million qubits. The move to get AI to do these algorithms and the rate at which hardware is improving, we see this today because we went from 10 to the power minus four to minus six in three months, right?

We have a line of sight to 10 to the power minus eight by 2029. The rate at which quantum computers are improving and algorithms are showing up says it's not going to be 2035 or 2040. It'll be sooner than that. That's the impetus to say, get to PQC now. There's no time to wait.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

What's the status? My belief is, and I've said it in multiple notes, you guys are at the lead in terms of both logical qubits and qubits. Where are you at this point? What's the error rate of what you can deliver? What's the number of qubits? What's the ramp for those who don't know you and haven't been watching you?

**Raj Hazra**  
*CEO, President / Quantinuum*

Sure. Where are we? Let me answer it in two ways. One is we are at the front of the pack by some. And what does that front mean? We are now at the machine Sol will have 100 logical qubits. Sol comes out second half of 2027 with an error rate of 10 to the power minus five. But we've already demonstrated on Helios how to get to the 10 to the power minus six. Of course, you don't get 100 logical qubits because Helios doesn't have enough physical qubits. Our overhead, how many physical qubits you need to build a logical qubit is in 20 to 30:1 versus 100:1 or even more than that with some of the neutral atom approaches.

We are leading the pack in number of logical qubits, the logical error rate, and the number of physical qubits you need to build a logical qubit, which is extremely important for the scale and size of a system. I'll give you some just hard measurements. Today, there is between Sandia, us, NVIDIA, and now IBM and Google are also measuring against it, a benchmark called QuOps. I know it sounds funny, but basically what it is it says, "How long of a computation can you do, and how much of a computation can you do before you run into errors?" Our score on that is 1,500. Google, which is considered kind of state-of-the-art as well, is 216. And IBM, which, as you see their Investor Day today, they're talking about leading in speed and reliability, is actually 204.

We are about 7x further ahead in terms of the size of computation that we can reliably do. Why does that matter? Because the larger that number is, the more-complex applications in chemistry, in optimization, in simulation, you can do.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Makes perfect sense. Peter, I want to make sure I'm leaving it open for you with questions. I'm going to continue on the line for one more second on that. The next version, Apollo, is 2029, correct? What's the estimate of how many Again, there's a trade-off of logical error rate versus number of logical qubits, but what's the parameter set you're expecting to grow in basically two years?

**Raj Hazra**  
*CEO, President / Quantinuum*

What we've done is we've designed Apollo to not be a point design, but gives you a trade space between the number of logical qubits you want and the error rate. That's simply because the applications we are working on today have that Some things are what I call fast and scrappy. Some things have to be really, really accurate, like chemistry. But what the minimum set is, we're going to have 100+ logical qubits, could be 125, 150 in Apollo, but they're fully fault-tolerant. What that means is not that there's absence of faults, but every fault in every operation will be error-corrected. Right? That's what full fault tolerance means, and that means you can run really long circuits or programs because you're actually correcting the errors. We get to 10 to the power of eight and higher than that by using full fault tolerance.

As long as you don't have full fault tolerance, what happens is you'll hit a fault at some point, and you won't be able to correct it. Right? Full fault tolerance means every act, every operation has a error-corrected recovery, and that's what gives us this ability with Apollo to unlock large chemistry, biology, materials use cases.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Makes sense. Taking it back to the quantum, the concern issue, at that scale, you're still not at the point, at least based on the current algorithms, of instantaneously or in real- time or anything close to that of being able to crack one of these things. You are-

**Raj Hazra**  
*CEO, President / Quantinuum*

Certainly from-

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Right.

**Raj Hazra**  
*CEO, President / Quantinuum*

Certainly from the resource estimates on the algorithmic side, even the best resource estimates today are far beyond what Apollo will do, and we believe Apollo will be the best-performing machine in 2029 when we bring it to the market. So even the best of the best will not be able to, in real- time or anything meaningful, like within hours, be able to break RSA. Now, having said that, what has AI taught us? Never say never.

**Peter Weed**  
*Senior Analyst / Bernstein*

Well, I think the never say never you're talking about is the progress of math, right? It used to be that it was N divided by one, then N divided by two, then N divided by three in terms of number of

**Raj Hazra**  
*CEO, President / Quantinuum*

That's right,

**Peter Weed**  
*Senior Analyst / Bernstein*

at least in polynomial time, the number of explorations you had to do. So that's getting smaller and smaller and smaller. And perhaps the advancements from the AI and labs that have effectively talked about those are suggesting that we could make further math improvements even on the quantum side.

**Raj Hazra**  
*CEO, President / Quantinuum*

Oh, absolutely. I mean, what you'll see is N to the power of 1 million and N to the power of 100 are both polynomials, right? They're both polynomial time algorithms. But if you can get from N to the power of 1 million to N to the power of 100, that's night and day difference in your actual runtime of the problem. And so that's what we see happening.

**Peter Weed**  
*Senior Analyst / Bernstein*

With what you think will be accessible kind of on a three to five-year time horizon, you said, like, "Look, it's not in real- time," but I do think that you're implying that perhaps in a shorter amount of time than we could do with current line of sight with traditional computers. What is that shorter amount of time? Is that a week? Is that a month? Like, what's that kind of time horizon that you would have to run this

**Raj Hazra**  
*CEO, President / Quantinuum*

Again, I can't tell you that. If I did, I'd be taking things out of my body cavities that no one should do, right? What I can tell you is exponentially that time will start going down as the polynomial comes down, right? And so the best bet for us is to get to PQC sooner rather than Look, this is markedly different from the Y2K problem, Peter. In Y2K, you knew exactly how many hours, minutes, and seconds happened before shit hit the fan. Here, you don't know. It could be tomorrow. It could be five years later. For the fact that you're hosting the world's economy on these cyber defenses, what risk do you want to take, right? I mean, if this was Y2K, I'd say, "Man, I know I have this much time. I have to get this many systems strength updated.

I know exactly what changes to make in the code." We don't know. I mean, and it goes back to this fundamental understanding of the fundamental underlying mathematics. The assumption is they're too hard. There are no known algorithms that can be implemented on the best-of-class computers available today. But from a mathematician's perspective, that's an ineffective proof that says, "Just because I don't know, there is none." What AI is proving is if you work at it hard enough, there are algorithms, and you can even make them better over time. And so there is no, "You're safe up to X." You have to go to PQC now, and it's your best bet.

**Peter Weed**  
*Senior Analyst / Bernstein*

Now, some of the mechanisms that people are using, even on traditional approaches, are key rotations and these types of things. I think it goes to your point of, even as we get to the point of being able to solve these problems, it's unlikely they will be solved in minutes or hours. It could take days or longer. And so if you're chunking up your encryption, it kind of makes it harder and harder to break encryption.

**Raj Hazra**  
*CEO, President / Quantinuum*

Absolutely.

**Peter Weed**  
*Senior Analyst / Bernstein*

Are you seeing mechanisms that people are using? I realize that you don't really work in cybersecurity, but as somebody who probably cares for your own life and other things that you're watching, what gives you some confidence around the steps that organizations are taking that we're going in the right direction? Or do you feel like it's not being taken seriously enough yet, and more needs to be done?

**Raj Hazra**  
*CEO, President / Quantinuum*

Before I answer your question, Peter, if you will allow me, I will correct your question a little bit.

**Peter Weed**  
*Senior Analyst / Bernstein*

Okay.

**Raj Hazra**  
*CEO, President / Quantinuum*

We are in-

**Peter Weed**  
*Senior Analyst / Bernstein*

Hang on. I don't ask great questions, so I like better ones.

**Raj Hazra**  
*CEO, President / Quantinuum*

No, no. Correct your question, as in the premise there that we, Quantinuum, are not in cybersecurity. Our first product was a product that said, in cryptography, there are two ways you can If cryptography is what's protecting your house, Peter, I can get in one of two ways. I can smash the lock, or I can steal your key. Most attacks are today about stealing the key because smashing lock is this hard, we've been talking about. We had a product, whether it's in PQC or before PQC in current land, the keys are harder to steal or guess because they are encrypted with quantum randomness, which is mathematically the highest entropy you can get in there for the hardest to guess, right? Of course, physical stealing is a different thing, but digitally guessing them, it becomes impossible.

We've been in this space, just not in the implementing the algorithm space, because all those algorithms are classic, right? But where the quantum comes in is all those algorithms have a vulnerability, which is the key. Protecting the key with quantum hardening, as we have a product called Quantum Origin, which we work with JPMC and others to deploy as POCs within a regulated enterprise. I'll leave that for a second. I just wanted to make sure we are not seen as, "Hey, you have nothing to do with cybersecurity [inaudible]

**Peter Weed**  
*Senior Analyst / Bernstein*

Yeah, yeah. We should talk, I mean, the vault technology and protecting that-

**Raj Hazra**  
*CEO, President / Quantinuum*

Exactly.

**Peter Weed**  
*Senior Analyst / Bernstein*

And why that's important.

**Raj Hazra**  
*CEO, President / Quantinuum*

Getting to your other question, which is the heart of your question, look, I think generally AI is today seen as a super kid, right? So people go, "Wow, if it can do that." And what I'm seeing is the culmination of executive orders, the culmination of these results, the downside risk of being slow to move. When I talk to CEOs, either within my customers or partner groups, there is now a serious, "We've got to go do this." If you look at a boardroom, 10 years ago, it was, "What's our cloud strategy?" Then it became, "What's our big data strategy? What's our AI strategy?" And today, that, "What's our PQC strategy?" or "What's our cyber strategy?" is a very leading and loud voice. So I feel reassured that people aren't going, "Oh, come on. We've got 27,000 things to work on.

This thing is not it." Right? Now, the speed at which this can be done is really the question, right? We can mandate that everything has to go, at least the key signing has to be in 2030. This is a lot of work. And so getting it done as a priority is what will make the difference, because remember, this is like you're changing the locks on the house while And it's not like the thieves are taking a day off, right? So you're changing the locks of the house while the thieves are still trying to steal. So it's kind of a real-time, in situ upheaval on your infrastructure, and CISOs' lives aren't easy. But the good thing is they have resources, right? Getting to PQC, getting to hardening of PQCs is very possible because this is not a question of we don't know the technologies.

This is a question of engineering to put it in.

**Peter Weed**  
*Senior Analyst / Bernstein*

What are some of those kind of complexity points? Obviously, you're focused on helping better secure the vault and keep people from being able to break in and steal keys. It's like your valet's got the key box. You're trying to keep people out of the key box. So that's one place where there's some risk, and it'd be interesting to hear kind of like how that business is doing for you and how that plays. But when you look at that kind of pace of rollout and what needs to get done, what do you think are some of the kind of critical investments that need to be made along with the kind of securing the vault more substantially?

**Raj Hazra**  
*CEO, President / Quantinuum*

The primary in the Like, when we talk to our CISO and when I talk to my CISO, for instance, we are also on the receiving end of this as a public company growing in this space in a critical technology area. It is about the infrastructure, and there are three things to it. One is the technology. You actually have to get PQC solutions in, and these, as you know, cybersecurity is going from a point solution to what we call a layered solution. So you kind of have to build moats, assuming each of those moats can be breached, but then relying on the fact that not all can be breached at the same time. It is zero defense, zero trust. These are a combination of technology, policy, and governance, and you kind of have to align all those three and go through it, right?

Then, of course, there's validation, right? You can't just put it in and say, "I hope it works." You have to go through a validation cycle. None of this is new. It's just the complexity of it and the number of gears that have to move at the same time and have to be validated against a common governance. I mean, governance changes. When you're in PQC land and you're doing it differently, there are certain policies and sets for what's called layered defense and zero trust within the organization, right? It comes down to even people. It affects people. I mean, why do you have multifactor authentication? Because you're actually not trusted. Your device is not trusted. So, on every access from or to the device, you have to authenticate. Lifetimes of authentication, like when it says, "Remember my computer," how long does that remain?

Those policies have to be revisited. So it's very intrusive, and you need a system-level thinking and an implementation plan. And then, of course, go aggressively once you, as part of your PQC plan, get into the heart. Don't leave the side door open even though you've kind of bolted your front door, which is exactly what the key preservation or the key protection is.

**Peter Weed**  
*Senior Analyst / Bernstein*

Do you see gaps in the technology available from vendors today, or is this mostly the human work? This is like, we need more solutions integrators, people that actually have

**Raj Hazra**  
*CEO, President / Quantinuum*

There are some. I think it's less about actual core technology because those exist and are being done. It is really the validation of the stack and how many suppliers are there, the capacity of the supply chain to get this done in two or three years or whatever the right target is for an organization. That needs to be looked at. But it's not like, "Man, we don't know what kind of chip could ever do a PQC encryption." That's not true. I mean, those problems have been solved. And if it's a big enough market, which it is, solutions will show up in a hurry, trust me.

**Peter Weed**  
*Senior Analyst / Bernstein*

I mean, on the hardware side, obviously, most hardware has gone PQC several years ago, and it's more about kind of remaining refresh cycles

**Raj Hazra**  
*CEO, President / Quantinuum*

Exactly

**Peter Weed**  
*Senior Analyst / Bernstein*

that need to go on there. At the software layer, it's plugging things in, even things that are exposed like boot ROMs. I mean, the thing is we've just added multifactor authentication.

**Raj Hazra**  
*CEO, President / Quantinuum*

Yeah, I mean.

**Peter Weed**  
*Senior Analyst / Bernstein*

Add a hash to the BIOS so that you can check the BIOS.

**Raj Hazra**  
*CEO, President / Quantinuum*

Exactly. I mean, 10 years ago when Apple first did root of trust, right, using the Intel CPU, we were like, "Wow, someone's booting with the root of trust." Now it's common in every cellphone. You pick up your cellphone, it's got a hardware root of trust, and it's booting from a signed BIOS.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Raj?

**Peter Weed**  
*Senior Analyst / Bernstein*

Go ahead, Mark.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Can you explain what Quantum Origin does and why it's different so that we can set some level on some of that parts of the problem?

**Raj Hazra**  
*CEO, President / Quantinuum*

Sure. Very quickly, before I put what Quantum Origin is, what you do is, for encrypting anything, you need a key. And that key, the private key is what you have, and the public key is what's visible, but the two parties only can deal with the private key. To generate a key, which is a number, how do you generate a number? You use a random number generator, right?

**Peter Weed**  
*Senior Analyst / Bernstein*

Right.

**Raj Hazra**  
*CEO, President / Quantinuum*

How good the random number generator is, which is how random is the random number generator, is a sign of how resilient your key is. Because if my numbers were one, two, three, four, five, it's kind of like passwords, right? If it was obvious, then you could guess it.

**Peter Weed**  
*Senior Analyst / Bernstein*

Right.

**Raj Hazra**  
*CEO, President / Quantinuum*

Today, there are software random number generators that use algorithmic approaches like Lehmer generators that go modulus of primes and kind of approaches will give you repeatable random numbers. But if you look at how random they are, they all have patterns. Even hardware generators, like noise on the hardware, has systematic bias. And you can actually, when you do spectral tests on it, you'll see various frequencies that stand out, which means there's signal in it. Signal is bad. You need entropy, which is no signal, and it looks totally random. That is what a quantum computer does natively. Quantum states can be generated that are mathematically provably random, because quantum, when you run a quantum simulation or you just energize a circuit, you can make it completely random and not entangled, right?

Quantum seeds are harder, much harder to guess, even when you run them through spectral tests. They look flat. What we did is we took that property and embodied it in a product. What do we do? Instead of generating the actual key, we generate a seed, which you can The longer the seed, the more resilient it is to guessing or the spectral signal. And then using that seed, an institution or an enterprise can generate as many keys as you want, right? Because you can generate literally trillions of keys before you start repeating the keys because of the randomness and the size of randomness in the seed.

What we did is we built a protocol and a product where a company could say, "I'll buy the seed from you, and I'll have my own setup." Not a quantum computer, it's a classical computer to generate multiple keys from that seed. We even went one step further because when you go into a regulated industry, you need to be able to certify that that seed came from a quantum computer and wasn't spoofed by a classical computer. So we came up with something called certified randomness as part of this product, working with JPMC that said, "Okay, you get the seed, but now there's a test for whether it was generated by a quantum computer or a classical computer." And that is a set of things that, based on the seed, a classical computer has to do to generate the same seed.

Of course, the classical computer takes a lot longer to generate the same seed, if at all it can generate it. So that was the test of, no, this is highly likely that came from a quantum computer. So we built something, the one that doesn't require the certification is built into things like the Thales hardware key, for instance, or network solution providers who are encrypting traffic, east-west traffic in a data center, and they have a session protocol. Right now, what you're seeing and what you're hearing is actually encrypted by Zoom. That's a session. This is a webinar session, and that session is encrypted. That requires an encryption key, right?

Zoom probably doesn't say, "My God, before Mark talks to Raj, we better certify this came from a quantum computer." But on the other hand, a JPMC, a credit card transaction might actually require that, right? Initializing your PIN might say, "Okay, let's make sure that the random number you're using is actually, for liability and other reasons, it came from a quantum computer." And that's where certified randomness. So we built that product to do both the non-certified and the certified version, and it fits into today's RSA PKI infrastructure.

**Peter Weed**  
*Senior Analyst / Bernstein*

What's the risk?

**Raj Hazra**  
*CEO, President / Quantinuum*

So for a

**Peter Weed**  
*Senior Analyst / Bernstein*

if you're not using a quantum-generated seed, as we get towards quantum computers? How is that risky relative to just the length of the bit, the length of the passcode?

**Raj Hazra**  
*CEO, President / Quantinuum*

It is very risky, Peter, exactly as you said, for the reason. Guessing a seed, the more computational power you have, it's easier to guess because you can run multiple hypotheses in parallel and check more things on the spectral test, right? As quantum computers outpace classical computers and things in numerical computation that is necessary here, and they get very, very powerful, the key becomes just as much, if not more, a vulnerability than the lock, right? This has been seen over the last 20, 30 years of cybersecurity. People try to steal passwords before they try to break the actual password mechanism, the checking mechanism in the server, right? These keys are the vulnerability surfaces, and either they're guessed or stolen.

That's what we have to make sure, that it's not just the PQC algorithm, and then everybody has the key to the most secure lock in the world. Then that doesn't really celebrate.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

We've got Nitesh on the phone here. We haven't had him, given him a chance. The solutions such as Quantum Origin, how do you price it the way that it makes business sense? Is it simply that it sells because it's more reliable or more secure, or are the economics make sense? Can you give us any sense on that part of the business? It's relatively small, and everyone focuses on the big, on Apollo and everything else, but this is a solid business that's there.

**Nitesh Sharan**  
*CFO / Quantinuum*

I think first to put the architecture of our monetization models, we're a full-stack quantum computing company, so we provide those advanced quantum systems that Raj described earlier, and our roadmap is leading, and there's number of qubits, logical qubits, fidelity, all the components that give us a lead. We build on top of it a software layer that has solutions like Quantum Origin, like a chemistry application, like InQuanto, and several others, and those are growing rapidly as the capabilities of each system grows. The types of algorithms you can do grow. AI amplifies. It's a virtuous cycle of how we can do more and more applications for different verticals. We also have a services layer on top, which is for particular systems. There could be onboarding, implementation, activation services. There's ongoing support.

For people who are earlier in their quantum journey, just really getting them up to where they need to be, and that can be certainly in this topic of cybersecurity and cryptography. It could be on applications for drug discovery. The way we package generally is our monetization thread follows that. We have hardware capabilities we deliver. We deliver those on-prem and cloud, and we provide ratable subscription. Think of it as like token-based economics delivery, but also for customers, like we in an earnings call not long ago talked about a solution sale to Oracle. We can deliver them on-prem. We have those in Japan and Singapore and other enterprises. We also, for many of our customers on a unit basis, we sell cloud services, and those cloud services are comprising both the hardware access, the compute, the capabilities, but also the developer platform, Nexus.

We just had a launch, I believe it was just a couple days ago, where we were talking about advancements and progress on our portfolio that comes with developer tools, third-party libraries, access to capabilities or programming language that allows people to drive hybrid computation, moving from classical to hybrid to quantum. We have on top of that again, like the application layer. These are all can be priced in individual bases. They can be part of a broader solution. They are, to your point, the particular Quantum Origin is a small part of the revenue today, but it is a huge market for us, as is materials, chemistry, life sciences, financial services. And really the biggest point is that we provide choice. If a customer wants just access point solution, we enable that.

If they want to provide a buy a full stack solution, then we enable that as well.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Right. Hopefully, you're not offering up the, you can rent the quantum capabilities to break other people's keys as a business. Obviously, you must be using it for testing of those types of systems.

**Nitesh Sharan**  
*CFO / Quantinuum*

For sure. I just make a point. I think you guys hammered it, but just to me, one of the biggest premises that hopefully come across [inaudible] , if the shift between if and when is aggressively moving towards when, you may not with precision know the when, but there's a whole ecosystem of people need to be aware that there's a lot of people going and capturing sensitive data, harvesting it now, and potentially looking to decrypt it later, which is sort of the mantra that people need to be worried about. To your point, we have solutions to help with the defensive stance. We have solutions to help people on their journey to get more protective as AI capabilities accelerate, as we move more aggressively into quantum solutions.

We're definitely in service of helping people protect sensitive information, and that's part of the overall capabilities we provide.

**Peter Weed**  
*Senior Analyst / Bernstein*

We've been talking about the threats, by the way, associated with the labs increasing mathematics. Are there things that are coming out of the work and capabilities there that are actually speeding your own development towards more reliable quantum computing looking forward?

**Raj Hazra**  
*CEO, President / Quantinuum*

Actually, let me take that, Nitesh, if you're okay with it. We have a very focused effort at looking at AI to improve quantum computers, the ones we build. And I'll tell you exactly where we're doing those. First is the use of machine learning in quantum error correction. Quantum error correction is not a deterministic activity. And where the errors are likely to occur, what the error actually is, and how to fix it is a probabilistic job. We have now three generations of systems on our modality, and we have lots of data how these systems operate. Using AI to actually improve things like syndrome extraction, like what data do you actually extract and look at to determine where the error, detect the error and correct it? That's one area.

Some of the advances we made to get so far ahead of the rest of the crowd is exactly on that. We just announced the first real-time decode end-to-end using NVIDIA GPUs to actually speed up that AI-assisted error correction. That's one. The second is in the algorithm space, and this is kind of central to what we are looking at is what's both, if you come up with a problem, what's the best classical algorithm? Asking the AI to go look at the quantum algorithm space and decide what the relative benefits are on our architecture of the quantum algorithm over classical. Working with Hiverge, if you've heard of, it's a spin-out from Google, that basically is algorithm discovery. This is not about code optimization.

It's not like, "Hey, I have massive amounts of code." That we did two years ago, which is take a piece of code some human has written and simplify it, right? You get number of T-gates down, difficult to correct gates down. That is optimization. Now we are coming up with what is the best algorithm for finding the lowest energy state of the Hamiltonian of a complex molecule, right? And seeing if AI can provide an algorithm, at least as a starting point, that humans can then act on and modify, right? Algorithm discovery has become a very, very interesting, effective, and important part of our overall algorithms development plan.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Peter, to put in perspective, as both Nitesh and Raj said, they are a full-stack vendor. They are attacking the problem at all of the different levels. While the hardware may not be available of a certain size, they have simulators, et cetera, that allow them to continue the development of the higher levels of it. As the number of logical bits grow, the ability to solve even more massive and more important problems grow.

**Raj Hazra**  
*CEO, President / Quantinuum*

That is exactly right. We call it resource estimation. When we work with a pharma customer, we start with the simple molecule that they have. That's what we are doing with Pfizer, and we say, "This is what we can do to do a chemistry simulation. How does it age over time?" When Apollo comes, it's a much more complex molecule than we can handle. Putting down the roadmap of what the application of the algorithm can do that is then snapped to a hardware roadmap of logical qubits and error rates is what we do. When those machines are available, we develop those and implement those algorithms.

**Peter Weed**  
*Senior Analyst / Bernstein*

I was kind of also getting at, so it's great on the algorithm side. I was also wondering, on the actual hardware engineering itself, a lot of that is also deciding which paths to try to see whether or not you can get entanglement to work better and so on.

**Raj Hazra**  
*CEO, President / Quantinuum*

Yeah, I mean, there are certain things we are doing.

**Peter Weed**  
*Senior Analyst / Bernstein*

You've been able to get an acceleration of your own development path because of the use of these things.

**Raj Hazra**  
*CEO, President / Quantinuum*

Not just in the science, like understanding cooling behavior, right? And asking the AI to help model multiple cases at the same time beats somebody doing it. But the other thing is also in the engineering side, right? Asking AI to optimize a beam plate design so you actually have the least number of lasers that you need. And focusing the lasers is easier. I mean, that's an engineering task that slows down delivery of a system, takes down reliability of a system. So, we are using it there as well.

**Peter Weed**  
*Senior Analyst / Bernstein*

Because the thing that I reflect on, kind of like Mark, is I've been intrigued by quantum for multiple decades at this point, right? And it's such an interesting promise, but for a long time, I feel like it was always, we weren't making as much progress. Whereas now, for the first time, I think with some of your own roadmaps, for example, you can actually start pulling forward the roadmaps as opposed to they're always kind of pushing out a little bit because new things surprise you.

**Raj Hazra**  
*CEO, President / Quantinuum*

Exactly. It took us 10+ years to get to H1. It took us about three years to get to H2. I am not just talking systems and physical qubit sizes, I am talking about lowering errors as well. We went two orders of magnitude improvement in logical error rate on the same hardware in three months. That's how quickly we are, because we have crossed that threshold. Till our physical qubits achieved a certain amount of fidelity, it was a struggle to get error correction working. Once you go above that threshold, then you get this exponential speed up because something orthogonal, if you were doing a distance-5 code, you can do a distance-7 code, you can do a distance-9 code. That efficiency comes in once you have matured the technology, particularly number of qubits and the physical fidelity up to a certain point.

That is what others are struggling, particularly folks in neutral atoms and superconducting, just getting physical fidelities high enough to actually then start taking advantage of software like error correction to continue to scale the error rates down.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

The advantage you have is that you have got the right type of quantum particle you are using that is able to allow you to be able to build something of increasing scale and increasing complexity, and bring down the error rates. A lot of these other technologies just are hitting either roadblocks or scaling issues as they are trying to get bigger and bigger.

**Raj Hazra**  
*CEO, President / Quantinuum*

That's right. You are absolutely right. The one thing that is underappreciated several times is we have also built it in a way that developers can use. In many companies today, if you go see their machine and you say, "Well, if it wasn't you, but I was writing an algorithm, what would I need to know?" You kind of have to be part of that team. And that's where we were three, four years ago, like call XYZ, get this information, then write your code, then give it. We have built it for a developer platform. That's what Nexus is. We have got a software decoder in there. You can actually try multiple error correction codes as a library. For your application, you can link a distance-3 code, a distance-5 code. We have got that implemented as well, because my belief is it's not the technology.

It has to be accessible and usable technology that grows the market.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

I am going to ask Nitesh a question I have been wanting to ask for a while. As you go from Helios to Sol to Apollo, the number of logical qubits goes up, the error correction improves. How does the monetization, does it go at the same exponential scale? How does that change as you move up the stack?

**Nitesh Sharan**  
*CFO / Quantinuum*

Yeah, it moves up significantly, and I will underpin why. Each generation of system, when we talk about logical qubits going from in the neighborhood of 50 to 100 to hundreds, when you talk about fidelity improving magnitudes, 10 to the minus four, 10 to the minus five, 10 to the minus six, 10 to the minus eight, 10 to the minus 10, the value unlock for our customers is exponential. It's massive magnitude because now you are breaking ground in molecular level interactions that were just intractable. They are intractable in classical infrastructure that you can now discover. If you think of the value for a pharmaceutical company that has a 20-year patent life on a drug that in current eco, takes them 10 years to develop a drug that maybe AI can accelerate that to seven, eight years, well, AI plus quantum can get that in four or five years.

That level of value extract in terms of the recurring revenue that they generate or the profit that they can generate, we know from our pipeline, from our advanced discussions with budget owners, from people who are determinants of where they are going to invest their future IT spend, we know that that is a step function each generation we go forward. So if a current generation Helios system, and we have commented about some of this publicly, those systems in the business, either through cloud, multi-tenancy, distribution of economics, or on-prem sales, these are high tens of millions of dollars worth of system value. At Sol, which is right now positioned to be a cloud system, we know the economic value is a step change increase.

When you get to Apollo, it fully fault tolerant, and particularly being what we see as our lead, maintaining and extending our lead to be there first, that's a value of a system that's well north of hundreds of millions of dollars. If you look at what people pay today for the largest supercomputers in the world, El Capitan, Frontier, Colossus, et cetera, with the insatiable compute demand that's out there, we know the value of those systems are, again, high hundreds of millions of dollars, if not crossing into billions of dollars worth of value. That's how we see our pipeline developing. That's how we see the value of the system, how we price these systems. I will say, and Raj can assert this in terms of the commercial conversations we're having or even with sovereign partners, pricing is not the question people push on.

It's capability, it's unlock, it's how fast can you get there, because they know the advantage that comes by moving from a world where we're talking about language models improving the language of mathematics and the language of computer science, to moving to the era of operating at the level of nature and understanding complex molecular interactions or new materials, new science that can be unlocked. That's why our customers are not pushing on sort of the value. We see that in our map. We do believe, and we've articulated through our IPO journey and other conversations with you, Mark, and others, that we do see hypergrowth era that we're in now moves to exponential growth and escape velocity as we get to fault tolerance and towards the end of this decade. That's certainly baked into our plan, and that's why we're so aggressively moving towards that.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Makes perfect sense. Peter, were there any questions I didn't even ask on the slide or any follow-up you want before we run out of time?

**Peter Weed**  
*Senior Analyst / Bernstein*

We only have a few minutes left, and it's been super helpful. I mean, obviously, I care a lot about the cyber side, and it's impressive the things you guys are doing with the quantum seeds and helping banks and others create better vaults to store their keys. I appreciate all the answers that you've provided there a lot. Thank you.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Excellent. I'm going to pull it here, give you an extra two minutes. If anyone else has questions on it, on the topic, reach out to myself, Peter. We can reach out to the team at Quantinuum. As I've said earlier on, I've known this team for 10 years, and every time I talk to them, I'm more and more impressed by the depth and breadth of knowledge. Raj, thank you so much in, I think, shedding light on what is a scary and unknown area, and why the pressure is on to Peter's companies and companies in general now finally to change what they're doing so they can secure their data.

As Nitesh, you mentioned before, it's got to get done even before this gets broken, because the bad guys are probably backing up everything that's on the internet, and once they got the technology, they're going to go back over the old stuff, and they're going to decrypt it and go read which stuff that could be of value in there. Really very helpful laying it out, and I much appreciate it. Thank you.

**Nitesh Sharan**  
*CFO / Quantinuum*

Thanks for your time.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

My pleasure. Thank you. Thanks, everyone.

**Raj Hazra**  
*CEO, President / Quantinuum*

Thank you.

**Mark Moerdler**  
*Analyst, Managing Director, SVP / Bernstein*

Speak soon.

**Raj Hazra**  
*CEO, President / Quantinuum*

Appreciate it. Thanks.
