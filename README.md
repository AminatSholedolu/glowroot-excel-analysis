# Glowroot Naturals : Field Activation Performance (2026)
![Header Image](Header%20Image.png)



 ## The Executive Summary
Between April 6 and May 16, 2026, 20 field promoters logged 1,506 activity records across 10 Lagos areas and 15 retail outlets, delivering 6,498 total completed task units (led by 4,681 samples distributed and 821 sales conversions). Overall operational health is steady, with a 75.0% completion rate (1,130 records completed), an average completion time of 26.4 minutes, and an average quality score of 76.9%. However, 14.5% of logged activities (219 records) are overdue and 10.4% (157 records) remain pending, concentrated primarily in a few specific areas and promoters.

### Business Context
Glowroot Naturals is a consumer-goods brand that runs in-store retail field activations across major supermarkets and malls in Lagos (including Shoprite, SPAR, Justrite, Ebeano, and Grand Square). Between April 6 and May 16, 2026, the company deployed 20 field promoters across 10 Lagos areas and 15 outlets to drive product trial, compliance, and sales through five core activities: Samples Distributed, Product Demos, Outlet Visits, Compliance Checks, and Sales Conversions.

 ##### Objectives
1. What is the overall task completion rate, volume of tasks completed, and average quality score across the campaign period?
2. Which task types generate the highest volume, and which ones take the longest to complete or experience the highest overdue rates?
3. Which Lagos areas and retail outlets lead or lag in task volume, completion rate, and execution quality?
4. How do individual promoters compare in terms of speed (average completion time), output (tasks completed), and quality score?
5. Where are the biggest overdue bottlenecks, and what concrete actions can improve field execution?

##### Data Overview
The workbook (glowroot excel dashboard.xlsx) contains 1,506 records and 9 fields (no missing values or exact duplicate rows) across 5 sheets—Dashboard, Raw Data, Pivot Activity, Pivot Efficiency, and Pivot Status—capturing 36 active logging days from April 6 to May 16, 2026. The underlying source table (Glowroot) tracks 6,498 total task units executed by 20 promoters across 10 Lagos areas, 15 retail outlets, and 5 task types.

###### Key Findings
• Out of 1,506 logged assignments, 1,130 (75.03%) were completed on time, 219 (14.54%) were overdue, and 157 (10.42%) remained pending.
​• Samples Distributed accounted for 72.04% of total units completed (4,681 of 6,498) in an average of 19.23 minutes.
• Conversely, Product Demos averaged 39.70 minutes—more than twice as long as compliance checks (14.45 mins)—and posted the lowest completion rate (71.39%).
​• Yaba delivered the most completed tasks (1,164), the fastest average time (23.84 mins), and the highest completion rate (80.09%). 
• Ikorodu (SPAR Ikorodu) recorded the slowest turnaround (29.57 mins), lowest quality score (73%), and lowest completion rate (66.94%).
​• Fatima Sule led in total output (498 tasks, 84% quality, 21.39 mins average), while Chuka Obi led in reliability (91.67% completion rate, 85% quality).
• At the other end, three promoters—Peter Osagie, Segun Ogundipe, and Ngozi Iwu—averaged ~33 minutes per task, ~65–66% quality scores, and completion rates below 60%.

####### Data Cleaning and Transformation

To ensure accuracy and prepare the workbook for pivot-table analysis and reporting, the following steps were performed and verified:
​• Structural & Completeness Audit: Verified all 1,506 rows and 9 columns for missing (null) values and confirmed 0 blank entries across all fields.
​• Duplicate Check: Audited the full table for exact duplicate logs and confirmed 0 duplicate rows.
​• Standardization & Formatting: Ensured Date entries were formatted consistently as dates (YYYY-MM-DD), Quality Score (%) was stored as decimals/percentages (ranging from 40% to 100%), and Completion Time (mins) and Tasks Completed were numeric integers.
​• Pivot Table Modeling: Built three summary pivot sheets directly from Raw Data to structure the core analysis:
​• Sum of Tasks Completed cross-tabulated by Outlet Name and Task Type.
​Pivot Efficiency: Average of Completion Time (mins) by Promoter Name.
​• Count of Task Type records grouped by Status (Completed, Overdue, Pending).

######## Detailed Findings & Analysis
​Across the 36 active reporting days, the team recorded 6,498 completed task units (averaging 4.31 units per log; median 1, max 29). Overall completion time averaged 26.37 minutes (median 25 mins, range 5–61 mins), and execution quality averaged 76.94% (median 77%, range 40%–100%). With nearly 1 in 7 tasks (14.54%) going overdue, reducing overdue counts represents the clearest lever for improving operational performance.

Promoter Productivity & Quality
Top Performers:
Fatima Sule: 498 tasks completed, 21.39 mins avg, 84% quality, 85.87% completion rate.
Chuka Obi: 267 tasks completed, 23.56 mins avg, 85% quality, 91.67% completion rate (only 3 overdue).
Kelvin Eze: 208 tasks completed, 23.94 mins avg, 86% quality (highest in team), 84.31% completion rate (only 2 overdue).
Promoters Requiring Support:
Peter Osagie: 332 tasks, 32.95 mins avg, 66% quality, 49.23% completion rate (19 overdue).
Segun Ogundipe: 359 tasks, 33.06 mins avg, 65% quality, 53.23% completion rate (18 overdue).
Ngozi Iwu: 195 tasks, 33.33 mins avg, 65% quality, 59.26% completion rate (14 overdue).

######### Recommendations
1. Re-baseline Product Demo Scheduling: Increase standard time allocations for Product Demo assignments from ~25–30 minutes to 40–45 minutes per session to eliminate unrealistic deadlines and cut overdue logs.
2. Launch Targeted Coaching for Outlier Promoters: Pair Peter Osagie, Segun Ogundipe, and Ngozi Iwu in a 2-week peer-shadowing program with top performers (Fatima Sule, Chuka Obi, and Kelvin Eze) to improve task pacing (targeting under 27 mins) and raise quality scores from ~65% to the team baseline of 77%+.
3. Conduct Outlet Audits in Ikorodu and Ajah: Investigate foot-traffic, store-access, or supervisor bottlenecks at SPAR Ikorodu and Ebeano Supermarket Ajah. Replicating best practices from Addide Supermarket Yaba (21.82 mins, 84.55% completion) can lift underperforming outlets.
4. Implement Weekly Overdue Alerts: Introduce a mid-week status check focusing specifically on the Pending (157) and Overdue (219) buckets so supervisors can reassign or assist stalled tasks before campaign close

######### Tools Used
Microsoft Excel: Data storage, auditing, data cleaning, and pivot table modeling (Pivot Activity, Pivot Efficiency, Pivot Status).

########### Conclusion
Over the six-week period from April 6 to May 16, 2026, the field promoter team delivered 6,498 completed tasks with solid baseline quality (76.94%) and a 75.03% completion rate. By addressing three concentrated friction points—unrealistic timing on product demos, targeted coaching for three underperforming promoters, and localized support in Ikorodu and Ajah—operations management can meaningfully reduce the 14.54% overdue rate and scale high-efficiency execution across all 15 Lagos outlets.



