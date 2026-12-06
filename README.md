# Compliance Without Comparability: What 31 Million Moderation Decisions Actually Record

*Bach Gia Phan · Data: EU DSA Transparency Database, global light archive, 26 October 2026*

## I. Introduction

The EU's Digital Services Act requires online platforms to submit a structured record of every content moderation decision to a public database, on the theory that a common schema lets anyone compare enforcement across platforms. I take a look at one day of that database, 26 October 2026, and find that it holds 31,263,337 such records, and they tell a different story. AliExpress files 99.9% of its decisions under "other violation of terms and conditions". Shopify files 100.0% under "unsafe and prohibited products". Amazon Store files 81.4% under "consumer information". All three are compliant, yet their records say little about what each platform actually moderates.

In this paper, I argue that the statements of reasons platforms submit to the DSA Transparency Database are formally compliant but fail at what the database was built to do: they cannot be meaningfully compared across platforms, and they disclose less about enforcement than they appear to. For most of its volume, the database records how each platform configured its reporting, not what it enforces. After describing the database (section II), I show how its categories are used (sections III to V), then show that the same pattern appears in a second field (section VI).

## II. What the Data Is

Under Article 17 of the DSA, when a platform restricts a user’s content or account (removing a post, demoting it, demonetising it, suspending the account), it must give the affected user a statement of reasons. The statement says what was restricted, on what grounds, whether automation was involved, and how to appeal. Platforms must also submit these statements, stripped of personal data, to a public database run by the Commission. Before the DSA, moderation transparency meant voluntary reports: aggregate figures, in categories each platform defined for itself, with no underlying records to check them against.

The purpose of this public database is to ensure that submissions are mandatory, records are per decision, and every platform reports in a common schema rather than its own terms. These requirements promise two important virtues. The first is verifiability: anyone can aggregate the records themselves instead of trusting a platform’s summary. The second is comparability: because every platform fills the same fields from the same list of permitted values, their records can be set side by side. This paper questions the second promise.

I am not the first person to examine this data. The Commission runs its own dashboard. There are also plenty of published academic work on this issue.

## III. Most Decisions Sit Outside of the Harm Taxonomy

Every statement of reasons must carry a category from a fixed list. The list names the harms the DSA was written to address, including illegal or harmful speech, protection of minors, self-harm, cyber violence, and threats to civic discourse and elections. It also has a catch-all: a violation of the platform's own terms and conditions that fits none of the named categories. Most decisions end up in the catch-all:

```sql
SELECT Category, COUNT(*) AS "Statements", ROUND(100.0 * COUNT(*) / SUM(COUNT (*)) OVER (), 2) AS "Share"
FROM 'C:\dsa\dsa.parquet'
GROUP BY category
ORDER BY "Statements" DESC;
```

| Category | Statements | Share |
|---|---:|---:|
| Other violation of terms and conditions | 27,290,659 | 87.29% |
| Consumer information | 1,337,954 | 4.28% |
| Unsafe and prohibited products | 1,062,501 | 3.40% |
| Scams and fraud | 565,276 | 1.81% |
| Intellectual property infringements | 406,043 | 1.30% |
| Violence | 212,311 | 0.68% |
| Illegal or harmful speech | 154,425 | 0.49% |
| Protection of minors | 71,167 | 0.23% |
| Cyber violence | 50,600 | 0.16% |
| Self-harm | 38,522 | 0.12% |
| Data protection and privacy | 25,911 | 0.08% |
| Animal welfare | 23,089 | 0.07% |
| Civic discourse or elections | 13,769 | 0.04% |
| Risk for public security | 9,658 | 0.03% |
| Not specified (notice) | 1,449 | <0.01% |
| Cyber violence against women | 3 | <0.01% |

Of the 31 million decisions, 87.3% are filed under the catch-all category. Among the named categories, the largest are commercial: consumer information, unsafe products, scams, and IP together account for 10.8%. The harms that dominated public debate about the DSA barely register. Protection of minors is 0.23% of decisions, self-harm 0.12%, and civic discourse and elections 0.04%. Speech, minors, cyber violence, self-harm and elections combined come to 1.05%.

But this doesn’t mean that these harms are being neglected. Legitimately harmful content that gets removed can still be categorized in a catch-all term. A platform could be doing a great job at mitigating the harms in the bottom half of the table without categorizing them in their reports to the DSA according to their harm taxonomy. Either way, a regulator trying to count child-safety decisions on a platform can’t do it from this field.

The obvious objection is that this is an artefact of e-commerce platforms: two online shopping platforms produce most of the volume of statements. A mislabeled product listing that is removed isn’t harmful in any of the ways the harm taxonomy sets out to map. This objection is reasonable, and I will examine whether it holds in the next section.

## IV. Responding to the Objection

The objection deserves its strongest form first. Volume in the database is heavily concentrated in two shopping platforms:

```sql
SELECT
  platform_name AS "Platform",
  COUNT(*) AS "Statements",
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS "Share"
FROM 'C:\dsa\dsa.parquet'
GROUP BY platform_name
ORDER BY "Statements" DESC
LIMIT 2;
```

| Platform | Statements | Share |
|---|---:|---:|
| Google Shopping | 17,193,669 | 55.00% |
| AliExpress | 7,597,126 | 24.30% |

Two shopping platforms account for 79.3% of all decisions. Much of marketplace moderation is listing checks: a duplicate product, a listing in the wrong category, a banned keyword in a title. None of that is hate speech or a risk to minors, so for many of these decisions, “Others” may simply be the accurate label. This objection makes a testable hypothesis: If I remove e-commerce from the picture, then I should see the proportion of the catch-all categories shrink significantly, and other harm categories in the taxonomy come into prominence. To test it, I restricted the data to seven platforms built around user-generated content, where the taxonomy’s named harms are most likely to occur: Facebook, Instagram, TikTok, YouTube, Pinterest, Roblox, and Discord. I ran the following SQL query:

```sql
WITH social AS (
  SELECT *
  FROM 'C:\dsa\dsa.parquet'
  WHERE platform_name IN ('Facebook', 'Instagram', 'TikTok', 'YouTube',
                          'Pinterest', 'Roblox', 'Discord Netherlands B.V.')
)
SELECT
  category,
  COUNT(*) AS "Statements",
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS "Share"
FROM social
GROUP BY category
ORDER BY "Statements" DESC;
```

| Category | Statements | Share |
|---|---:|---:|
| Other violation of terms and conditions | 1,997,046 | 65.86% |
| Scams and fraud | 376,538 | 12.42% |
| Violence | 175,603 | 5.79% |
| Illegal or harmful speech | 121,737 | 4.01% |
| Unsafe and prohibited products | 104,355 | 3.44% |
| Intellectual property infringements | 76,250 | 2.51% |
| Protection of minors | 45,694 | 1.51% |
| Self-harm | 38,018 | 1.25% |
| Consumer information | 30,413 | 1.00% |
| Cyber violence | 28,247 | 0.93% |
| Data protection and privacy violations | 15,648 | 0.52% |
| Civic discourse or elections | 13,708 | 0.45% |
| Risk for public security | 8,911 | 0.29% |
| Animal welfare | 140 | <0.01% |
| **Total** | **3,032,308** | **100.00%** |

The seven platforms account for 3,032,308 statements, under a tenth of the day’s total. Within them, the objection is partly right. The catch-all falls from 87.29% across all platforms to 65.86%, a drop of more than 20 points, and the named categories start to carry real weight. Scams and fraud rise from 1.81% to 12.42%, violence from 0.68% to 5.79%, and illegal or harmful speech from 0.49% to 4.01%: together 22.2% of decisions, against 3.0% in the full database. Protection of minors and self-harm, both under a quarter of a percent overall, each pass 1%.

The low figures in section III turn out to be diluted rather than absent. Comparing this table with the one in section III, these seven platforms account for 13,708 of the 13,769 decisions labelled elections (99.6%), 38,018 of the 38,522 labelled self-harm (98.7%), 175,603 of the 212,311 labelled violence (82.7%), and 121,737 of the 154,425 labelled illegal or harmful speech (78.8%). This shows that where those labels are used, they are used where online social interactions are expected.

The objection still fails on its central prediction. Even on the platforms the harm taxonomy was most plainly designed for, approximately two decisions in three are still filed in the “Others” category. A catch-all that holds 65.9% of decisions on Facebook, Instagram, TikTok and YouTube can’t be explained by e-commerce. Thus, although e-commerce inflates the figure, most decisions are still filed outside the taxonomy, even where it should fit best. The next section will examine whether platforms’ records are transparent and can be compared.

## V. The Spread and the Wrong Metric

Platforms doing similar work report opposite records, so their records can't be compared. And the obvious way to judge which records say more rewards the wrong platforms. One table shows both:

```sql
WITH counts AS (
  SELECT platform_name, category, COUNT(*) AS n
  FROM 'C:\dsa\dsa.parquet'
  GROUP BY platform_name, category
)
SELECT
  platform_name AS "Platform",
  SUM(n) AS "Statements",
  ROUND(100.0 * SUM(CASE WHEN category = 'STATEMENT_CATEGORY_OTHER_VIOLATION_TC'
                         THEN n ELSE 0 END) / SUM(n), 1) AS "Catch-all share",
  arg_max(category, n) AS "Top category",
  ROUND(100.0 * MAX(n) / SUM(n), 1) AS "Top category share"
FROM counts
GROUP BY platform_name
HAVING SUM(n) >= 10000
ORDER BY "Top category share" DESC, "Platform";
```

The first step counts each platform's statements in each category. The second works out, for each platform, two shares of its total: the share filed as "other", and the share in its single largest category, whichever that is. `arg_max(category, n)` names that category. Only platforms with at least 10,000 statements on the day are included.

| Platform | Statements | Catch-all share | Top category | Top category share |
|---|---:|---:|---|---:|
| Shopify | 369,511 | 0.0% | Unsafe and prohibited products | 100.0% |
| AliExpress | 7,597,126 | 99.9% | Other violation of T&C | 99.9% |
| BlaBlaCar | 10,408 | 99.9% | Other violation of T&C | 99.9% |
| EMAG.BG | 29,471 | 99.8% | Other violation of T&C | 99.8% |
| EMAG.RO | 172,827 | 99.8% | Other violation of T&C | 99.8% |
| Hotel Hideaway | 15,155 | 0.1% | Illegal or harmful speech | 99.1% |
| Trustpilot | 22,446 | 99.1% | Other violation of T&C | 99.1% |
| EMAG.HU | 33,861 | 98.8% | Other violation of T&C | 98.8% |
| Takeaway.com | 14,026 | 98.1% | Other violation of T&C | 98.1% |
| Google Shopping | 17,193,669 | 97.1% | Other violation of T&C | 97.1% |
| Idealo | 345,790 | 89.7% | Other violation of T&C | 89.7% |
| OTTO Market | 27,408 | 83.8% | Other violation of T&C | 83.8% |
| Amazon Store | 1,571,927 | 3.0% | Consumer information | 81.4% |
| Miravia | 11,412 | 80.7% | Other violation of T&C | 80.7% |
| eBay | 24,834 | 79.5% | Other violation of T&C | 79.5% |
| Facebook | 1,587,317 | 77.9% | Other violation of T&C | 77.9% |
| XVideos | 20,272 | 0.2% | Scams and fraud | 77.3% |
| X | 23,316 | 13.4% | Scams and fraud | 76.4% |
| Joom | 28,909 | 72.4% | Other violation of T&C | 72.4% |
| Roblox | 243,869 | 71.4% | Other violation of T&C | 71.4% |
| LOVOO | 10,769 | 65.6% | Other violation of T&C | 65.6% |
| Discord | 40,284 | 15.0% | Protection of minors | 65.2% |
| Instagram | 254,394 | 64.2% | Other violation of T&C | 64.2% |
| Booking.com | 13,772 | 53.4% | Other violation of T&C | 53.4% |
| TikTok | 328,876 | 52.8% | Other violation of T&C | 52.8% |
| Wallapop | 15,143 | 48.9% | Other violation of T&C | 48.9% |
| YouTube | 165,750 | 46.6% | Other violation of T&C | 46.6% |
| Temu | 186,157 | 31.1% | Unsafe and prohibited products | 42.7% |
| Google Maps | 116,346 | 40.8% | Scams and fraud | 41.2% |
| Pinterest | 411,818 | 40.4% | Other violation of T&C | 40.4% |
| Kleinanzeigen | 29,264 | 14.8% | Unsafe and prohibited products | 39.5% |
| Snapchat | 28,602 | 34.6% | Violence | 34.8% |
| Vinted | 183,513 | 34.7% | Other violation of T&C | 34.7% |

If catch-all share reflected what platforms moderate, platforms doing similar work would cluster together. Instead, the catch-all column runs from 0.0% to 99.9%, and the spread within sectors is as wide as the spread between them. AliExpress and Temu run the same cross-border marketplace model, yet AliExpress files 99.9% of its decisions as "other" and Temu 31.1%. Amazon Store, which sells similar goods to the same consumers, files 3.0%. Among social platforms, Facebook files 77.9% while X files 13.4%. When platforms doing the same work sit at opposite ends of the scale, the content they handle can't be what puts them there. What remains is how each platform mapped its own rules onto the DSA's categories. This is an inference rather than a proof, since the light archive leaves out the free-text reasons that would let me check individual labels. But no plausible difference in content between AliExpress and Amazon accounts for this big of a disparity.

The catch-all column also suggests a ranking, with AliExpress the least transparent platform and Shopify the most. The last column shows why that ranking fails. Shopify files 0.0% as "other" but 100.0% of its 369,511 decisions under unsafe and prohibited products. Like AliExpress, it gives one answer to every decision, and the catch-all measure only notices when that answer happens to be "other". The two columns differ exactly where the catch-all measure misleads. Amazon Store's 3.0% becomes 81.4% in consumer information, X's 13.4% becomes 76.4% in scams and fraud, and Hotel Hideaway's 0.1% becomes 99.1% in illegal or harmful speech. Judged by concentration in any single category, most platforms report a near-constant category, a pattern I will call constant reporting: 20 of 33 put more than 70% of their decisions in one category, and 10 put more than 90%. Those 10 alone account for roughly four in five statements in the database. High concentration doesn't prove a label is wrong, because a platform could in principle moderate only one kind of content. But the field then tells a reader nothing meaningful about a platform’s enforcement decisions. This section has established the basis for our understanding of the comparability and transparency issues. The catch-all column shows that platforms’ records can’t be compared; the top-category column shows that they don’t disclose as much as we would expect.

## VI. The Problem of Constant Reporting in Decision Automation

Perhaps the constant reporting problem is just a result of a bad fit between the taxonomy and the platforms’ own rules; and to improve it we just need to create an even more robust taxonomy. This is reasonably plausible, but when we look at decision automation we will see that the constant reporting problem is not merely a problem of a bad-fitting list. The decision automation field has three options rather than sixteen, and it asks about a platform’s own process rather than requiring it to translate its rules into someone else’s terms.

Each statement of reasons records whether the decision was taken automatically: fully, partially, or not at all. Across the database as a whole, all three answers are common. Broken down by platform, that variety disappears:

```sql
SELECT
  platform_name AS "Platform",
  COUNT(*) AS "Statements",
  ROUND(100.0 * SUM(CASE WHEN automated_decision LIKE '%FULLY%'
                         THEN 1 ELSE 0 END) / COUNT(*), 1) AS "Fully automated",
  ROUND(100.0 * SUM(CASE WHEN automated_decision LIKE '%PARTIALLY%'
                         THEN 1 ELSE 0 END) / COUNT(*), 1) AS "Partially automated",
  ROUND(100.0 * SUM(CASE WHEN automated_decision LIKE '%NOT_AUTOMATED%'
                         THEN 1 ELSE 0 END) / COUNT(*), 1) AS "Not automated"
FROM 'C:\dsa\dsa.parquet'
GROUP BY platform_name
HAVING COUNT(*) >= 10000
ORDER BY "Fully automated" DESC, "Platform";
```

| Platform | Statements | Fully automated | Partially automated | Not automated |
|---|---:|---:|---:|---:|
| Idealo | 345,790 | 100.0% | 0.0% | 0.0% |
| Shopify | 369,511 | 100.0% | 0.0% | 0.0% |
| Joom | 28,909 | 99.8% | 0.0% | 0.2% |
| Hotel Hideaway | 15,155 | 99.2% | 0.8% | 0.0% |
| Miravia | 11,412 | 99.2% | 0.0% | 0.8% |
| Temu | 186,157 | 99.0% | 0.3% | 0.6% |
| BlaBlaCar | 10,408 | 98.0% | 0.0% | 2.0% |
| X | 23,316 | 97.1% | 0.0% | 2.9% |
| OTTO Market | 27,408 | 96.3% | 0.0% | 3.7% |
| Trustpilot | 22,446 | 95.5% | 0.0% | 4.5% |
| Roblox | 243,869 | 95.2% | 0.0% | 4.8% |
| eBay | 24,834 | 89.1% | 1.4% | 9.5% |
| Google Maps | 116,346 | 85.7% | 2.6% | 11.7% |
| TikTok | 328,876 | 81.2% | 0.0% | 18.8% |
| Wallapop | 15,143 | 74.0% | 0.0% | 26.0% |
| Google Shopping | 17,193,669 | 63.5% | 0.0% | 36.5% |
| YouTube | 165,750 | 51.3% | 6.8% | 41.9% |
| Vinted | 183,513 | 30.0% | 0.0% | 70.0% |
| Discord | 40,284 | 26.5% | 0.0% | 73.5% |
| Snapchat | 28,602 | 26.0% | 0.0% | 74.0% |
| Amazon Store | 1,571,927 | 14.5% | 85.5% | 0.0% |
| LOVOO | 10,769 | 14.4% | 0.0% | 85.6% |
| Booking.com | 13,772 | 13.0% | 81.0% | 6.0% |
| Kleinanzeigen | 29,264 | 8.8% | 0.0% | 91.2% |
| AliExpress | 7,597,126 | 4.4% | 95.6% | 0.0% |
| Pinterest | 411,818 | 3.7% | 95.5% | 0.8% |
| Takeaway.com | 14,026 | 1.9% | 0.0% | 98.1% |
| EMAG.BG | 29,471 | 0.0% | 0.0% | 100.0% |
| EMAG.HU | 33,861 | 0.0% | 0.0% | 100.0% |
| EMAG.RO | 172,827 | 0.0% | 0.0% | 100.0% |
| Facebook | 1,587,317 | 0.0% | 99.4% | 0.6% |
| Instagram | 254,394 | 0.0% | 98.9% | 1.1% |
| XVideos | 20,272 | 0.0% | 0.3% | 99.7% |

Twenty of the 33 platforms report at least 95% of their decisions under a single automation value. Shopify and Idealo report 100.0% as fully automated. The three EMAG platforms report 100.0% as not automated. Facebook reports 99.4% as partially automated, and Instagram 98.9%. None of these platforms describes a mix of methods. Each describes one method applied to almost every decision.

Unsurprisingly, the platforms that report constants here are also largely the ones that reported constants in the previous section. Of the ten platforms that put at least 90% of their decisions in one category, nine also report at least 95% under one automation value. Shopify files 100.0% in one category and 100.0% as fully automated. AliExpress files 99.9% as “other” and 95.6% as partially automated. The EMAG platforms file 98.8% to 99.8% as “other” and 100.0% as not automated. The overlap isn’t perfect: Pinterest spreads its decisions across categories but reports 95.5% as partially automated, and Google Shopping does the reverse. But it’s close enough to matter for the argument. If constant reporting were a flaw in how the category list was designed, it would show up in the category field and nowhere else. Instead it appears in an unrelated field on mostly the same platforms, which suggests the cause lies in how those platforms fill in the schema, not in any one part of it.

Constant reporting isn't inevitable, though. Four platforms report real variation in both fields: their largest category holds under half their decisions, and no automation value holds more than 80%. YouTube is the clearest case. Its largest category holds 46.6% of its decisions, and it is the only platform to use all three automation values in meaningful amounts: 51.3% fully automated, 6.8% partially and 41.9% not automated. Vinted, Snapchat and Wallapop meet the same test, though each splits between just two automation values. Variation doesn't prove these records are accurate, since a varied label can still be wrong. But it shows that the fields can carry information about individual decisions, and that the same schema, under the same obligations, allows it. Most platforms report a constant, but the schema doesn't force them to.

## VII. Limitations

Four limitations bound these findings. First, the data covers a single day, 26 October 2026. That's enough to show how platforms fill in the schema, since a platform's reporting setup is unlikely to change from one day to the next, but it can't show trends over time. Second, the light archive leaves out the free-text reasons platforms give for each decision. I can show that a platform files almost every decision under one category, but not whether those labels match the decisions behind them. Third, every field is self-reported. Nothing in the database is independently verified, so this paper describes what platforms say about their decisions, not what they did. Finally, some submissions use non-standard CSV escaping and needed a relaxed parser before they could be read.

## VIII. Conclusion

The DSA Transparency Database was built on a reasonable theory: if every moderation decision is recorded in a common schema, anyone can compare platforms for themselves. One day of that record shows that the theory doesn't hold. Most platforms give one answer to every decision, whether that's 99.9% of decisions as "other", 100.0% as unsafe products, or 99.4% as partially automated. Which answer a platform gives varies across platforms doing the same work, and the pattern repeats in a field that needs almost no translation. The database records how each platform set up its reporting more than what each one moderates. Every submission is formally valid, yet the comparison the schema was meant to enable doesn't follow from them.

This also affects how platforms are judged. A reader using the obvious measure, the catch-all share, would rank Amazon Store (3.0% "other") above YouTube (46.6%). Yet YouTube's record is the more informative: its largest category holds under half its decisions, and it uses all three automation values. Amazon files 81.4% under one category and 85.5% as partially automated. As things stand, a platform that reports variation can look worse than one that reports a constant.

The cause is in how the system is designed, not in how individual platforms behave, and so is the fix. The schema lists the permitted values for each field but says nothing about how answers should be spread across them, so a platform can comply while saying almost nothing. A simple check would expose this: flag any platform whose reports put, say, more than 90% of decisions under a single value in any field. High concentration can be legitimate, so a flag should prompt an explanation, not a penalty. But YouTube, Vinted, Snapchat and Wallapop show that varied reporting is achievable under the current schema. The flag would ask other platforms to do what these four already do. Compliance and transparency are not the same thing, and this database shows the gap between them.
