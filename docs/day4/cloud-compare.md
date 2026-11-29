# Cloud ETL Platforms: Compare and Contrast

!!! success "Compare and contrast at least three cloud computing platforms"

!!! abstract "K14: The uses of on-demand Cloud computing platform(s) in a public or private environment such as Amazon AWS, Google Cloud, Hadoop, IBM Cloud, Salesforce and Microsoft Azure."

!!! abstract "K20: Types and uses of data engineering tools and applications in own organisation."

!!! question "If HomeSphere had to pick one cloud platform for its ETL pipeline, which would you recommend - and why?"

## The scenario

HomeSphere wants to move off the manual, hand-built pipeline you have been running all week and onto a fully managed cloud platform. Leadership has asked for a short pitch comparing the three major providers before they commit.

Your group will be assigned **one platform**: AWS, Azure, or Google Cloud.

---

## HomeSphere at full size

All week you have worked with a 30-row sample, small enough to see every problem by eye. The real feeds are much bigger:

| Source | Volume |
| --- | --- |
| Sales Orders | ~6,000 order lines a day - over 30,000 on Black Friday |
| Customers | ~400,000 registered |
| IoT events | ~250,000 installed devices, each sending a reading every 5 minutes - 72 million events a day |
| Customer support | ~1,200 tickets a day |

What the business needs:

- The daily sales dashboard refreshed by 07:00
- An alert within 5 minutes when a customer's device goes offline
- 3 years of history kept for trend reporting
- Customer data stored in the UK

Excel stops at 1,048,576 rows. Sales Orders alone would fill that in about 6 months. The IoT feed fills it in 21 minutes.

---

## Your task

For your assigned platform, work out:

| | Your answer |
| --- | --- |
| **Extract** - what service(s) would pull data from files and APIs? | |
| **Transform** - what service(s) would clean and reshape the data? | |
| **Load / store** - where would the finished data land? | |
| **Orchestrate** - what schedules and monitors the pipeline? | |
| **Cost model** - roughly how is this priced (per job, per hour, per GB)? | |
| **Scale** - how would it handle 72 million IoT events a day, and the 5-minute alert? | |
| **Biggest strength** for a scenario like HomeSphere | |
| **Biggest limitation or risk** | |

You do not need to become an expert in the platform - a confident best guess from vendor docs or product pages is fine.

---

## Report Back

*Pitch your platform to the class:*

- Which services would carry HomeSphere's pipeline, end to end?
- What is the strongest reason to choose this platform?
- What would make you hesitate to recommend it?

After all three pitches, as a class: **which platform actually fits HomeSphere best, and why did the other two lose?**
