# jameel-demo-landing-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Done-For-You Sales Team</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* CSS Reset/Normalization */
        *, *::before, *::after { box-sizing: border-box; }
        body, h1, h2, h3, h4, p, figure, blockquote, dl, dd { margin: 0; }
        html, body { overflow-x: hidden; }

        body {
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            background-color: #0a0a0a;
            color: #e5e5e5;
        }

        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');

        .hero-section {
            background: linear-gradient(180deg, #1a1a1a 0%, #0a0a0a 100%);
        }
        
        .cta-button {
            transition: all 0.3s ease;
            box-shadow: 0px 4px 15px rgba(250, 204, 21, 0.2);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0px 6px 20px rgba(250, 204, 21, 0.4);
        }

        .fascination-headline {
            border-left: 3px solid #facc15;
            padding-left: 1rem;
        }

        .vsl-container {
            position: relative;
            cursor: pointer;
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }

        .play-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80px;
            height: 80px;
            background-color: rgba(0, 0, 0, 0.6);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }
        
        .vsl-container:hover .play-button {
            transform: translate(-50%, -50%) scale(1.1);
            background-color: rgba(250, 204, 21, 0.8);
        }

        .play-button svg {
            width: 40px;
            height: 40px;
            fill: white;
            margin-left: 5px;
        }
    </style>
</head>
<body>

    <div class="w-full max-w-full">

        <!-- 1. INTERRUPT (HERO SECTION) -->
        <section class="hero-section py-12 md:py-20">
            <div class="container mx-auto px-6 w-full max-w-4xl text-center">
                <p class="text-yellow-400 font-bold tracking-wider uppercase">FOR THE COACH, CONSULTANT, OR AGENCY OWNER STUCK AT $15K/MO</p>
                <h1 class="text-4xl md:text-6xl font-black my-4 text-white leading-tight">How We Install a Team of A-Player Setters & Closers To Add An Extra $50,000 To Your Bottom Line In The Next 90 Days</h1>
                <h2 class="text-lg md:text-2xl text-gray-300 max-w-3xl mx-auto">...Without You Ever Having to Personally Take Another Sales Call, Chase a Lead, or Worry About Where The Next Client is Coming From.</h2>
                
                <div class="my-8 w-full max-w-2xl mx-auto">
                    <div class="vsl-container">
                        <img src="https://placehold.co/1280x720/1a1a1a/e5e5e5?text=Click+To+Watch" alt="Video Sales Letter Thumbnail" class="w-full h-auto">
                        <div class="play-button">
                            <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                        </div>
                    </div>
                </div>

                <a href="#sales-audit-call" class="cta-button inline-block bg-yellow-400 text-gray-900 font-bold text-xl py-4 px-10 rounded-lg shadow-lg uppercase tracking-wider">
                    Book My Free Sales Audit Call
                </a>
                <p class="text-gray-400 mt-2 text-sm">Find $50K+ In Hidden Revenue... Guaranteed.</p>
            </div>
        </section>

        <!-- Main Content Wrapper -->
        <main class="py-12 md:py-20 bg-gray-900">
            <div class="container mx-auto px-6 w-full max-w-3xl space-y-16">

                <!-- 2. ENGAGE & AGITATE (PROBLEM IDENTIFICATION) -->
                <section>
                    <h2 class="fascination-headline text-3xl md:text-4xl font-bold mb-8 text-white">If You're Personally Handling Sales, You're Not The CEO... You're The Highest-Paid, Most Overworked Employee In Your Business.</h2>
                    
                    <p class="text-lg text-gray-300 mb-4">Does this sound familiar?</p>
                    <p class="text-lg text-gray-300 mb-4">You check your calendar first thing in the morning. A few calls booked. Good.</p>
                    <p class="text-lg text-gray-300 mb-4">Then the "no-shows" start rolling in. One after another.</p>
                    <p class="text-lg text-gray-300 mb-4">The calls you *do* take end with "I need to think about it," and you know you'll likely never hear from them again.</p>
                    <p class="text-lg text-gray-300 mb-4">You spend hours chasing leads in your DMs, sending follow-ups that get left on 'seen', and trying to figure out why your ad spend isn't turning into closed deals.</p>
                    <p class="text-lg text-gray-300 mb-4">You know you have a great service. You *know* you can help people.</p>
                    <p class="text-lg text-gray-300 mb-4">But you're stuck. Trapped in the daily grind of being the #1 (and only) salesperson.</p>
                    <p class="text-lg text-gray-300 mb-4">You've probably tried hiring a "closer" from a Facebook group... only to find they couldn't close a screen door.</p>
                    <p class="text-lg text-gray-300 mb-4">You've wasted money on freelancers who disappeared after a week, burning your leads and your cash along with them.</p>
                    <p class="text-lg text-gray-300 mb-4">The cost of *not* fixing this is immense. It's the family dinners you miss. It's the constant stress of unpredictable cash flow. It's the terrifying thought that your business might be stuck at this level... forever.</p>
                    <p class="text-lg text-gray-300 mb-4">But what if there was a way to install a predictable sales system with a team of killers who close deals for you?</p>
                    <p class="text-lg text-gray-300">A new way that doesn't involve guesswork, bad hires, or you being the bottleneck.</p>
                </section>

                <!-- 3. EDUCATE (ORIGIN STORY) -->
                <section>
                    <h2 class="fascination-headline text-3xl md:text-4xl font-bold mb-8 text-white">The "Hiring Mistake" That Nearly Cost Me My Entire Agency.</h2>
                    
                    <p class="text-lg text-gray-300 mb-4">A few years ago, I was exactly where you are.</p>
                    <p class="text-lg text-gray-300 mb-4">My agency was capped at around $30k a month. I was the sole salesperson, and I was drowning.</p>
                    <p class="text-lg text-gray-300 mb-4">I knew I needed help, so I did what everyone does. I hired a closer with a slick resume who talked a big game.</p>
                    <p class="text-lg text-gray-300 mb-4">For 60 days, he torched my hard-won, expensive leads. Our close rate plummeted. Cash flow dried up. I came dangerously close to having to let my team go.</p>
                    <p class="text-lg text-gray-300 mb-4">It was a nightmare.</p>
                    <p class="text-lg text-gray-300 mb-4">My big breakthrough came when I realized the problem wasn't just *who* I hired. The REAL problem was the *system*—or lack thereof—that he was plugged into.</p>
                    <p class="text-lg text-gray-300 mb-4">A great closer with a bad system is useless. A good closer with a great system is a killer.</p>
                    <p class="text-lg text-gray-300 mb-4">Conventional sales "training" fails because it gives you scripts but no system. Freelance sites fail because they give you people with no process.</p>
                    <p class="text-lg text-gray-300 mb-4">I stopped looking for a magical "sales unicorn" and started building a complete, plug-and-play sales *engine*. The scripts, the 90-day follow-up, the tracking... and a brutal, rigorous vetting process that only let the top 10% of applicants through.</p>
                    <p class="text-lg text-gray-300">It worked. My agency scaled past $100k/month, and I haven't taken a sales call myself in years. Now, we install that exact same system for our clients.</p>
                </section>

                <!-- 4. PRESENT THE GODFATHER OFFER (SOLUTION REVELATION) -->
                <section>
                    <h2 class="fascination-headline text-3xl md:text-4xl font-bold mb-8 text-white">Introducing: Your Done-For-You Sales Team & Predictable Revenue System.</h2>
                    <p class="text-lg text-gray-300 mb-6">This isn't a course. This isn't a directory of unvetted freelancers. We physically install a complete sales operation into your business. Here’s how our 3-step process works:</p>

                    <div class="space-y-6">
                        <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-2xl font-bold text-yellow-400 mb-2">Step 1: We Handcraft Your Front-End Sales System</h3>
                            <p class="text-gray-300">We don't use generic, flimsy scripts. We work with you to build a custom sales argument for your exact offer, creating powerful, tested scripts for your setters and closers that pre-sell appointments and handle objections with ease.</p>
                        </div>
                        <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-2xl font-bold text-yellow-400 mb-2">Step 2: We Build Your Back-End Follow-Up Engine</h3>
                            <p class="text-gray-300">80% of sales are made in the follow-up, yet most businesses have no process for it. We install a rock-solid, 90-day follow-up, referral, and upsell system to turn "not right now" leads into high-ticket clients, automatically.</p>
                        </div>
                        <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-2xl font-bold text-yellow-400 mb-2">Step 3: We Install Our Certified A-Player Setters & Closers</h3>
                            <p class="text-gray-300">We place our top-tier talent—the 10% who pass our strict certification—directly into your business. They already know the system. They are ready to start booking calls and closing deals from day one. You get to interview the final candidates to ensure a perfect fit.</p>
                        </div>
                    </div>

                    <p class="text-2xl font-bold my-8 text-center text-white">When you have a proven <span class="text-yellow-400">System</span> and the right <span class="text-yellow-400">People</span>... predictable growth is the only outcome.</p>

                    <ul class="text-lg text-gray-300 space-y-4 list-none p-0">
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A team of <span class="font-bold">certified setters</span> who fill your calendar with qualified, pre-sold prospects so you only speak with people ready to buy.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>An elite <span class="font-bold">high-ticket closer</span> who takes the calls and collects cash for you, making you a true CEO who works on the business, not in it.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>Custom-built <span class="font-bold">objection-handling scripts</span> that dismantle skepticism before it starts, turning you into the undeniable authority in your market.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A <span class="font-bold">90-day automated follow-up process</span> that recovers lost leads, giving you peace of mind that no money is being left on the table.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A built-in <span class="font-bold">referral and upsell engine</span> that creates new revenue streams from existing clients, so you can scale with confidence and stability.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>The ability to finally <span class="font-bold">step away from daily sales</span>, freeing up your time to focus on client delivery, scaling the business, or just taking a vacation.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A clear <span class="font-bold">tracking and management dashboard</span> that shows you exactly how your sales team is performing, giving you complete control without the micromanagement.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>The end of <span class="font-bold">unpredictable revenue months</span>, replaced by consistent cash flow that lets you build a business that serves your life, not the other way around.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A shortcut that avoids months of <span class="font-bold">wasted time and money</span> on bad hires, letting you plug into a proven system and see ROI in weeks, not years.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>The confidence that comes from having a <span class="font-bold">"real business"</span> with a professional sales department that runs without your constant input.</span></li>
                        <li class="flex items-start"><span class="text-yellow-400 mr-3 mt-1">✓</span><span>A <span class="font-bold">fully hands-off sales system</span> that brings in $50K-$100K+ per month, allowing you to finally achieve the financial and time freedom you started your business for.</span></li>
                    </ul>
                </section>
                
                <!-- 5. PROOF (PRODUCT INTRODUCTION) -->
                <section>
                    <h2 class="fascination-headline text-3xl md:text-4xl font-bold mb-8 text-white">Here's Everything We Install Into Your Business.</h2>
                    <p class="text-lg text-gray-300 mb-6">This is a complete, done-for-you installation of a high-performance sales operation. You get the people, the process, and the peace of mind.</p>
                    <div class="bg-gray-800 p-8 rounded-lg border border-yellow-500/30">
                        <ul class="space-y-4 text-lg text-gray-200">
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>1-2 Certified Appointment Setters:</strong> Your dedicated lead generation team.</li>
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>1 Certified High-Ticket Closer:</strong> Your dedicated revenue generator.</li>
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>Custom Setter & Closer "Battlecard" Scripts:</strong> Tailored specifically to your offer.</li>
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>Done-For-You 90-Day Follow-Up Process:</strong> Recaptures "lost" deals.</li>
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>Referral & Upsell Engine Scripts:</strong> Maximizes client lifetime value.</li>
                           <li class="flex items-center"><span class="text-yellow-400 font-bold mr-3 text-2xl">✓</span> <strong>Daily Tracking & Reporting Dashboard:</strong> Your command center for sales data.</li>
                        </ul>
                    </div>
                     <p class="text-lg text-gray-300 mt-6">You could spend the next 6-12 months and tens of thousands of dollars trying to build this yourself... and still get it wrong.</p>
                     <p class="text-lg text-gray-300">Or you can have us install our proven system and A-player team into your business in the next few weeks.</p>
                </section>

                <!-- 6. ADDRESS OBJECTIONS (FAQ SECTION) -->
                <section>
                    <h2 class="fascination-headline text-3xl md:text-4xl font-bold mb-8 text-white">Your Questions, Answered.</h2>
                    <div class="space-y-6">
                        <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-xl font-bold text-white">"This sounds expensive. What if I can't afford it?"</h3>
                            <p class="text-gray-300 mt-2">The real question is, can you afford to keep leaving $50,000 in potential revenue on the table every 90 days? This isn't an expense; it's an investment in a system designed to generate a significant return, fast. The entire system is built to pay for itself and then become the most profitable part of your business.</p>
                        </div>
                        <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-xl font-bold text-white">"How do I know your team will actually perform for my business?"</h3>
                            <p class="text-gray-300 mt-2">Because they're not just "trained," they are certified through our brutal 10% pass-rate system. More importantly, our interests are aligned. The entire engagement is backed by our '$50k In 90 Days' guarantee. If we don't find you the revenue, you get a full refund. We take all the risk.</p>
                        </div>
                         <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-xl font-bold text-white">"I'm worried about integrating strangers into my team and company culture."</h3>
                            <p class="text-gray-300 mt-2">We understand completely. That's why YOU get the final say. We'll present you with our top certified candidates who we believe are a great fit, and you conduct the final interviews to ensure they align with your values. They integrate into your Slack and communication channels just like an internal hire, but without the HR baggage.</p>
                        </div>
                         <div class="bg-gray-800 p-6 rounded-lg">
                            <h3 class="text-xl font-bold text-white">"Is this going to take up a lot of my time? I don't want to micromanage another person."</h3>
                            <p class="text-gray-300 mt-2">This system is designed to do the opposite: to buy back your time. We handle the ongoing performance management and provide you with a simple daily report. Your only job is to watch the qualified appointments show up on your calendar and see the "new client" notifications roll in.</p>
                        </div>
                    </div>
                </section>

                <!-- 7. REVERSE THE RISK & CALL TO ACTION (OFFER STRUCTURE) -->
                <section id="sales-audit-call" class="text-center bg-gray-800 p-8 rounded-lg border-2 border-yellow-400">
                    <h2 class="text-3xl md:text-4xl font-bold mb-4 text-white">Find $50,000 to $100,000 In Hidden Revenue In Your Business — Guaranteed.</h2>
                    <p class="text-lg text-gray-300 mb-6">The first step is a free, no-obligation Sales Audit call. On this call, we'll dive deep into your current sales process and show you exactly where the hidden revenue is. We'll map out a clear plan to get you to consistent $50k-$100k months.</p>
                    
                    <div class="my-6 border-t border-dashed border-gray-600 max-w-sm mx-auto"></div>
                    
                    <h3 class="text-2xl font-bold text-yellow-400">Our 'Find $50k' Guarantee</h3>
                    <p class="text-gray-300 max-w-2xl mx-auto my-4">We are so confident in our ability to get you results that we offer an unmatched guarantee: We will install our team and system, and if we can't identify at least $50,000 in new revenue opportunities for you within 90 days, we'll refund 100% of our fee. No fine print, no questions asked.</p>
                    
                    <div class="my-6 border-t border-dashed border-gray-600 max-w-sm mx-auto"></div>

                    <p class="text-lg text-white font-bold mb-4">We only onboard 5 new clients per month to ensure our team can give you their full attention and deliver world-class results.</p>
                    <p class="text-xl text-yellow-400 font-bold bg-gray-900 inline-block px-4 py-2 rounded">As of today, we have only 2 spots left for this month.</p>

                    <div class="mt-8">
                         <a href="#" class="cta-button inline-block bg-yellow-400 text-gray-900 font-bold text-xl py-4 px-10 rounded-lg shadow-lg uppercase tracking-wider">
                            Book My Free Sales Audit & Claim My Spot
                        </a>
                        <p class="text-gray-400 mt-2 text-sm">This is a 100% free, no-pressure strategy call.</p>
                    </div>
                </section>

            </div>
        </main>
        
        <footer class="bg-black py-6 text-center">
            <p class="text-gray-500">&copy; 2025 Your Company Name. All Rights Reserved.</p>
        </footer>

    </div>

</body>
</html>
