# VOD Platform Engagement Analysis

## Project Overview

This project explores user viewing behavior on **Vidio**, a major Indonesian video streaming platform, using a large-scale playback dataset. Each record in the dataset represents a **single playback event**, containing information about the platform used, playback duration, completion status, device environment, and content metadata.

The primary goal of this analysis is to determine **which platform users most keenly use to watch Vidio content**.

To answer this question, the analysis focuses on comparing user engagement across platforms using key behavioral metrics such as **number of viewing sessions, completion rate, and watch duration**.

---
## Pitch Deck Link
- https://www.canva.com/design/DAHDn20rLdk/CENM9RD9_r85Zrd5KGCqaQ/edit?utm_content=DAHDn20rLdk&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
---

## Business Question

**Which platform do users most keenly use to watch Vidio content?**

“Keenly watching” is defined as a combination of:

- **High completion rate** (users finish videos they start)
- **Long watch duration** (users spend more time watching content)
- **Significant viewing volume** (platform has a meaningful number of sessions)

---

## Dataset

The dataset consists of **millions of playback sessions**, with each row representing one video playback event.

Key variables used in the analysis include:

- `platform` – device/platform used to watch content
- `play_duration` – duration of video playback
- `completed` – whether the video was completed
- `content_type` – VOD, livestream, or catchup
- `hash_play_id` – unique playback identifier

Because the full dataset is very large, a **20% random sample** was used for exploratory analysis to improve computational efficiency while preserving overall behavioral patterns.

---

## Methodology

The analysis followed a structured exploratory data analysis (EDA) process:

1. **Dataset inspection**
   - Understanding dataset structure, variables, and missing values

2. **Data preparation**
   - Handling missing values
   - Identifying structural missingness (e.g., livestream sessions may not have completion indicators)

3. **Content segmentation**
   - Separating **Video-on-Demand (VOD)** and **livestream** sessions
   - Engagement metrics primarily evaluated on **VOD content**

4. **Platform comparison**
   - Platform usage distribution
   - Platform × content type analysis
   - Engagement analysis using completion rate and watch duration

5. **Engagement visualization**
   - Bubble chart comparing platforms using:
     - Completion rate (x-axis)
     - Median watch time (y-axis)
     - Viewing volume (bubble size)

---

## Key Insights

- **Mobile platforms dominate Vidio consumption**, with web-mobile and Android accounting for the majority of viewing sessions.
- **Web-mobile acts as the primary entry point** for content discovery, particularly for VOD content.
- **Android app demonstrates stronger engagement**, with higher completion rates and longer viewing sessions.
- **TV platforms are primarily used for livestream viewing**, reflecting typical living-room viewing behavior.
- **Desktop usage is relatively limited**, reinforcing the mobile-first nature of Vidio consumption.

---

## Conclusion

While **web-mobile generates the highest number of viewing sessions**, engagement metrics reveal that **Android users demonstrate deeper viewing behavior**.

The **Android application combines strong engagement with substantial viewing volume**, making it the platform where **users most keenly watch Vidio content**.

---

## Tools Used

- **Python**
- **Pandas** for data manipulation
- **Matplotlib / visualization tools** for exploratory charts
- **Jupyter Notebook** for analysis workflow
- **Canva** for presentation visualizations

---

## Deliverables

- Exploratory Analysis Notebook
- Presentation Deck
- Visualizations explaining platform engagement patterns
