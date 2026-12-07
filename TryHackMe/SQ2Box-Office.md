# Box Office — TryHackMe CTF Walkthrough

| Challenge Metadata | Details |
| :--- | :--- |
| **Challenge Name** | Box Office |
| **Category** | File Forensics |
| **Difficulty** | Medium |
| **Points** | 30 |
| **Flag Format** | `ABC-DEFGH` (Three letters, a hyphen, five letters — not `THM{...}`) |

---

## Challenge Overview & Story

### ❄️ Word Travels Fast
By morning, the whole diner knew. Somebody had finally beaten the game, and the name on the relay was exactly the one Sheriff Hashley had always muttered about.

Then the TV over the counter cut out mid-forecast. Static, then a grin nobody in Cypher Creek needed introducing. The Bandit Yeti, broadcasting from the top of Mt. Ransommit, had a message for the five of you:

> “One careless click, and down you all fell,  
> Now stuck on my mountain, and freezing as well.  
> The trail to the top is a gate that I guard,  
> And the key that you crave, I have hidden it hard.  
> But I'm feeling quite festive, so here is your start:  
> This humble little message is hiding a part.  
> So look deep within, it's the game that we play.  
> I'll see you up top, or not, either way.”

Hashley had already pulled a copy off the diner's feed. She slid it across the counter.

> “He's never sent one of these before. Means you got under his fur.”

Whatever he's hiding, it's in that tape. Find it, and you're another 100m up the mountain.

### 🎯 Objective & Rules of Engagement
* **Objective:**
  * The Yeti swears his message holds the key to the climb. Find it.
  * Recover his code and submit it below to earn your provision.
* **Rules of Engagement:**
  * **Scope:** The Yeti's video message (`challenge-1794812965658.mp4`). There is no target machine. Grab the video from **Download Task Files**.
  * **Flag Format:** `ABC-DEFGH` (three letters, a hyphen, five letters), not `THM{...}`.
  * **AttackBox Note:** The AttackBox works too, if you'd rather use it. Getting the video onto it is up to you.
  * **Hint:** *"Press play first. He worked hard on it."*

---

## Step-by-Step Walkthrough

### Step 1: Initial File & Metadata Inspection
After downloading the task file (`challenge-1794812965658.mp4`), inspect its directory listing and examine its metadata using `exiftool` to verify its container format, duration, and properties.

```bash
ls
exiftool challenge-1794812965658.mp4
