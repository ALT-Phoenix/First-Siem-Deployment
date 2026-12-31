# first-siem-deployment
# Navigating the Dark: My First Wazuh SIEM Deployment & Atomic Red Team Experiments

*By Jeremiah Simmons*

> *"I want to see what's at the end too, but you know you shouldn't walk down there without a light, right?"*

Starting a new journey can stir up many emotions: anxiousness, fear, nervousness, and even doubt. Like wandering in the dark without a light—but lights come in many forms. 

I am Jeremiah Simmons, and I would like to shed some light on my journey, which may eventually become a light for you. As a mortgage closer, father, and basketball coach, I have used my determination, attention to detail, and ability to always remain a student to excel in these areas. However, I wasn't born with these skills. Some were taught, some developed, and others I had to learn. Throughout my life, I saw the lights and utilized the ones that would help me on my journey. 

You may be wondering what these lights were, and I am glad you asked. Some lights were my family, mentors, colleagues, coaches, teachers, friends, books, and what was already inside of me that I had to light up myself. I feel my transition into cybersecurity has been no different. Deploying a SIEM taught me how important it is to use the lights around you to pay attention to detail, gain knowledge through research, learn more, and stay determined even when it feels like you are in the dark. I am excited to share my experience and some of the lights I was able to utilize. I hope this will inspire you to grab the lights you need, whether you choose to explore cybersecurity or anything else in your life.

---

## Configuring Apache Logs in Wazuh SIEM

I chose to add Apache access and error logs from the Observer endpoint into the Wazuh SIEM. I decided to go with this one because the name reminded me of the Boeing AH-64 Apache, and true to form, I found out early I might be in over my head.

I started out researching how to add these logs to Wazuh by going directly to Wazuh's website, where I found several references on modifying the configuration to add these files. I also used Google and found prior forums from the cybersecurity community where a Wazuh support agent answered similar questions. At this point, I thought I was cooking with grease. 

In comes the water. I made changes to the Wazuh SIEM server by running `sudo nano /var/ossec/etc/ossec.conf` to add the configuration for the access and error logs. This is where my first mistake was found—I did not see any logs being generated after saving my configuration. Back into the dark I went.

### Troubleshooting Log Collection & Archiving

Upon further research and bouncing ideas off my tutors, I learned my Observer endpoint in Wazuh already had the Apache access and error logs set up by default. Now I had light to navigate what needed to be done next:

1. **Remove duplicate configuration:** I went back to the Wazuh SIEM server, ran `sudo nano /var/ossec/etc/ossec.conf` again, and deleted the redundant configuration I had added.
2. **Verify local logs:** On the Observer server, I ran `cat /var/log/apache2/access.log` to confirm the logs were being generated locally, which they were.
3. **Enable log archiving:** Because logs still weren't appearing, I checked whether Wazuh was archiving all incoming events. On the Wazuh SIEM server, I reviewed `sudo cat /var/ossec/etc/ossec.conf` and changed `<logall>no</logall>` to `<logall>yes</logall>` so Wazuh would keep and store all logs.
4. **Restart and verify:** After restarting Wazuh Manager (a great habit after every configuration change), I ran `sudo grep access.log /var/ossec/logs/archives/archives.log` on the Wazuh SIEM server and confirmed the logs were now being archived.

### Adjusting Rule Levels

The final step was checking the rules and rule levels. On the Wazuh SIEM server, I ran `sudo /var/ossec/bin/wazuh-logtest` and saw that the incoming log triggered at **level 0**, whereas Wazuh's default alert threshold is **level 3**. Wazuh would only display logs with a level 3 or higher.

To fix this, I located the corresponding ruleset file, ran `sudo nano /var/ossec/ruleset/rules/0245web_rules.xml`, and changed the rule level from `0` to `3`. After regenerating logs through iTop (an open-source IT management tool), my Apache logs finally appeared in Wazuh.

---

## Atomic Red Team (ART) Experiments

With logging working properly, I used **Atomic Red Team (ART)** to simulate real-world attacker techniques and verify how Wazuh detected and logged them.

### Experiment 1: Spearphishing Attachment (`T1566.001`)

In Experiment 1, I ran a phishing simulation using ART to mimic how an attacker sends malicious attachments or links to a user endpoint. Because phishing remains one of the most common initial access vectors, I chose **ART test T1566.001**, which recreates techniques relying on user interaction and script execution.

* **Initial hurdle:** After checking the test details and prerequisites, I ran the command to fetch prerequisites—assuming I needed prerequisites for all `T1566` tests. That threw an error stating Microsoft Word needed to be installed. Coming back the next day to reanalyze the output, I realized Microsoft Word was only required for **Test 2**, whereas I was running **Test 1**.
* **Execution & Cleanup:** I executed Test 1 for `T1566.001`, recorded my start and end timestamps, and ran the cleanup command so no test artifacts were left behind.
* **Wazuh Verification:** Filtering for the phishing logs in Wazuh confirmed the attack command was captured along with **Sysmon Event IDs 1, 3, and 11**. Notably, logs during this simulation can also surface under **MITRE ATT&CK T1070.004** (File Deletion) rather than `T1566.001`, reflecting how attackers cover their tracks after payload delivery.

### Experiment 2: Brute Force Password Guessing (`T1110.001`)

In Experiment 2, I simulated brute-force authentication attempts using **ART test T1110.001** ("kicking down doors and not taking any names") to observe how Wazuh responds to repeated failed logins and credential guessing.

* **Execution & Cleanup:** Applying what I learned from Experiment 1, I checked the test details and verified prerequisites first—confirming everything needed was already present. I executed `T1110.001`, logged my start and end timestamps, and ran the cleanup command.
* **Wazuh Verification:** Filtering for `T1110` in Wazuh confirmed **Sysmon Event ID 3**, repeated pfSense connection attempts, and the **Rule MITRE Technique** properly tagged as Brute Force. No doors were harmed during this test.

### Experiment 3: OS Credential Dumping – LSASS Memory (`T1003.001`)

In Experiment 3, I simulated credential access using **ART test T1003.001** to mimic how an attacker dumps credentials from Local Security Authority Subsystem Service (LSASS) memory to "live off the land" and move laterally post-exploitation.

* **Execution & Troubleshooting:** After checking the details and confirming prerequisites were already met, I ran into an error when executing the command with the session variable appended at the end. Removing that session variable allowed the command to execute cleanly. I recorded my timestamps and headed back to Wazuh.
* **Wazuh Verification:** Filtering for `T1003.001` in Wazuh revealed **Sysmon Event IDs 1, 10, and 17** (capturing memory dumping, LSASS access, and elevated activity) alongside **LSASS Memory** listed under the Rule MITRE Technique section.

---

## Key Findings & Takeaways

| Experiment | MITRE Technique | Expected & Observed Indicators | Key Lesson |
| :--- | :--- | :--- | :--- |
| **1. Phishing** | `T1566.001` (and `T1070.004`) | Sysmon Event IDs **1, 3, 11** + attack command | Attackers may trigger file deletion (`T1070.004`) to hide initial access artifacts. |
| **2. Brute Force** | `T1110.001` | Sysmon Event ID **3** + pfSense connection logs | Wazuh clearly maps repeated failed login telemetry to MITRE Brute Force rules. |
| **3. Credential Dumping** | `T1003.001` | Sysmon Event IDs **1, 10, 17** + LSASS Memory tag | Process access and memory-dumping behaviors are reliably flagged in real time. |

### Lessons Learned

* **Measure twice, cut once:** In SIEM configuration, there is a very small margin for error. Verify what is already configured by default before adding new rules—one small mistake can cost hours of troubleshooting.
* **Learn your SIEM platform first:** Spending time upfront learning how Wazuh handles default log paths, archiving (`<logall>`), and rule levels saves major headaches down the road.
* **Leverage Atomic Red Team:** ART's ability to display attack details, check prerequisites, and safely emulate adversary behaviors makes it an invaluable tool for anyone learning how attacks translate into SIEM telemetry.

---

## Acknowledgments

* **Atomic Red Team Creators & Maintainers:** Thank you to Brian Beyer, Casey Smith, Matt Graeber, Carrie Roberts, and the Red Canary community for building and maintaining an open-source resource that gives defenders a clear window into adversary tradecraft.
* **Cybersecurity Content Creators:** Shout-out to **Cyb3rMaddy**, **Aldi Bagus Sasmita**, and **Rajneesh Gupta**, whose YouTube walkthroughs on Atomic Red Team and Wazuh broke down test execution and log analysis step by step.
* **Tutors & Learning Coach:** Thank you to my tutors **Rick Rhaburn**, **Abygayle Ivey**, **Yeldar Yestayev**, **Ana De Jesus**, and my learning coach **Maria Khazarian**. Your encouragement and direction were my main lights whenever I felt in the dark.

---

## References

1. **Wazuh Documentation – Rules Syntax:** [https://wazuh.com](https://wazuh.com) — Guide on modifying Wazuh rule levels to surface incoming Apache events.
2. **Wazuh Documentation – Active Response Configuration:** [https://wazuh.com](https://wazuh.com) — Reference used while configuring and troubleshooting Wazuh log retention and responses.
3. **Atomic Red Team – T1566.001 (Spearphishing Attachment):** [https://atomicredteam.io](https://atomicredteam.io) (Updated 2025-12-17) — Reference guide used for Experiment 1.
4. **Cyb3rMaddy – Exploring Phishing with Atomic Red Team:** [https://youtube.com](https://youtube.com) (2024-12-04) — Walkthrough of executing the ART phishing test and inspecting Sysmon logs in Event Viewer.
5. **Atomic Red Team – T1110.001 (Brute Force: Password Guessing):** [https://atomicredteam.io](https://atomicredteam.io) (Updated 2025-12-17) — Reference guide used for Experiment 2.
6. **Aldi Bagus Sasmita – Wazuh Test with Atomic Red Team:** [https://youtube.com](https://youtube.com) (2023-12-03) — Walkthrough demonstrating how to run ART simulations and inspect `rule.mitre.techniques` inside Wazuh.
7. **Rajneesh Gupta – SSH Brute Force Attack Detection Using Wazuh:** [https://youtube.com](https://youtube.com) (2025-05-04) — Step-by-step tutorial on navigating Wazuh and identifying brute-force activity.
8. **Atomic Red Team – T1003.001 (OS Credential Dumping: LSASS Memory):** [https://atomicredteam.io](https://atomicredteam.io) (Updated 2025-12-17) — Reference guide used for Experiment 3.
