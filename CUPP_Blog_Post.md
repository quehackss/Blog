# Hacker Tool Series #1: CUPP — The Art of the Personalized Wordlist

*Welcome to the Hacker Tool Series — where I get my hands dirty with ethical hacking tools, break them down, and give you my honest take. No bullshit, just real exploration from a fellow learner in the field.*

---

## Password Cracking Is Personal

Password cracking is one of the most fascinating corners of cybersecurity for me. There's something almost puzzle-like about it. You've got some of the more popular tools like **Hashcat**, **John the Ripper**, and **CeWL** pulling heavy weight in this space, and they're all excellent. But having the right tools is only half the battle the real limiting factor is often the wordlist behind them.

Which brings me to one of the the most common mistakes people make when password cracking. 

Generic Wordlists. 

Yes, **rockyou.txt** is legendary. And sure, plenty of people still use `Password123` or `ThisIsMyP@ssword`. But most modern systems have password policies that make those a long shot. Cracking a real-world password with a spray-and-pray wordlist is often ineffective and unrealistic. 

Here's the thing though — **84% of people use at least one personal detail in their password** ([source](https://allaboutcookies.org/password-users-behavior-survey)). A birthday. A pet's name. A favorite team. Their kid's name followed by their birth year. People are predictable in deeply personal ways, and *that* is the attack surface that most generic tools miss.

Enter **CUPP**.

---

## What Is CUPP?

**CUPP** — *Common User Passwords Profiler* — is an open-source Python tool built to generate hyper-targeted wordlists based on what you know about a specific target. Instead of lobbing a million generic guesses at a hash, CUPP builds a custom, intelligence-driven wordlist tailored to one person.

Originally created by [Mebus](https://github.com/Mebus/cupp) and hosted on GitHub, CUPP is a staple in penetration testing and ethical hacking engagements. It takes the psychology of human password behavior and turns it into a sniper.

When you run CUPP in interactive mode, it asks you for details like:

- First and last name
- Nickname or username
- Date of birth
- Partner's name and birthday
- Child's name and birthday
- Pet's name
- Company or workplace name
- Custom keywords the target is known to use

From that profile, CUPP generates thousands of password candidates while automatically applying transformations like capitalizing first letters, appending years, substituting letters with numbers (`a → @`, `e → 3`, `i → 1`), and combining fields in the combinations a real human might actually use.

---

## Taking It for a Spin

So naturally, I had to try it. First thing I had to do is pull it down from GitHub:

```bash
git clone https://github.com/Mebus/cupp
cd cupp
python3 cupp.py -h
```

The `-h` flag gives you the full menu. Once you've got the lay of the land, you drop into interactive mode with:

```bash
python3 cupp.py -i
```

From there, CUPP walks you through a profile questionnaire for your target. I used a fake test profile to see the output. I also noticed that this tool has a **LEET mode**.

LEET (or 1337) mode replaces standard letters with numbers or symbols that visually resemble them:

| Letter | LEET Substitute |
|--------|-----------------|
| a      | @               |
| e      | 3               |
| i      | 1               |
| o      | 0               |
| s      | $               |

This adds another whole layer of password mutation, which is honestly where a lot of real-world passwords live. People think swapping an `a` for `@` makes their password clever. CUPP does a great job at creating those swaps as well. 

---

## Pros & Cons

### ✅ Pros

- **Highly targeted output** — Instead of millions of irrelevant guesses, you get a lean, focused wordlist with realistic candidates.
- **Leet mode built-in** — Automatic character substitutions add meaningful coverage without extra effort.
- **Beginner-friendly** — The interactive mode walks you through everything. No steep learning curve.
- **Free & open-source** — Maintained on GitHub, easy to clone and run anywhere.
- **Psychology-driven** — Built around how real humans actually construct passwords, not just common dictionary words.

### ❌ Cons

- **Requires OSINT first** — CUPP is only as good as the information you feed it. If you don't know your target, the output suffers.
- **No minimum password length setting** — You can't filter output to only generate candidates above a certain character count.
- **Limited depth controls** — Outside of keywords and the special characters toggle, there aren't many knobs to turn for fine-tuning mutation depth.
- **No built-in output filtering** — You get everything in one file. Post-processing is on you if you want to slim it down.

---

## The Verdict

CUPP is a solid tool and I genuinely enjoyed using it in a lab environment. It fills a real gap that generic wordlist tools leave wide open which is the *personal* angle. When your target is a specific person and you've done your recon, CUPP turns that information into actionable password candidates fast.

If I had to make one change it would be to add more granular controls like minimum password length, mutation depth settings, and specific special character parameters. As a profiler, it's great. As a fully customizable wordlist engine, it leaves a little room to grow.

That said, for beginners getting into ethical hacking and CTF labs? **Highly recommended.** It's educational, intuitive, and gives you a real appreciation for why personal information is such a security liability.

---

## Try It Yourself 🖥️

Ready to experiment in your own lab? Here's how to get started:

**1. Clone the repo**
```bash
git clone https://github.com/Mebus/cupp
cd cupp
```

**2. Check your options**
```bash
python3 cupp.py -h
```

**3. Run interactive mode with a test profile**
```bash
python3 cupp.py -i
```

Fill in the prompts using a fictional or lab-environment target. You should *never use this tool against real individuals without explicit written authorization.* When it asks about LEET mode, say yes. You'll thank yourself later.

**4. Review your wordlist**
```bash
cat <yourprofile>.txt | head -50
```

Take a look at what it generated. You might be surprised how quickly it surfaces the kind of passwords real people actually use.

---

*CUPP is a tool for authorized penetration testing and educational use only. Always ensure you have explicit written permission before testing any system or account you do not own.*

---

Follow along for more hands-on breakdowns. 