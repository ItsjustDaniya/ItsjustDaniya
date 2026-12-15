# Hey, I’m Daniya Ghoshal 🎮

When I’m not analysing products, I’m automating the work that gets in the way.

I’m a business analyst in Bengaluru. I’ve built **50+ data pipelines** and **30+ dashboards**. My favourite kind of question is “Why did that number move?” Especially when two dashboards disagree.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Say_hello-6451A2?style=flat-square)](https://www.linkedin.com/in/daniya-ghoshal-804a39285/)  [![Challenge](https://img.shields.io/badge/Play-Data_detective-076C61?style=flat-square)](#data-detective)

![Python](https://img.shields.io/badge/Python-344769?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-435482?style=flat-square&logo=postgresql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-65518C?style=flat-square)
![Metabase](https://img.shields.io/badge/Metabase-814D79?style=flat-square)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-944960?style=flat-square)

## Pick a project

<details>
<summary>🧾 LedgerLens · Where did the money go?</summary>

A store sells an item for ₹1,000. The platform takes ₹100, but the seller receives ₹870. Where’s the other ₹30?

My [LedgerLens prototype](https://github.com/ItsjustDaniya/LedgerLens) uses synthetic orders to explore that question. The idea is to match orders, fees, refunds and payouts so a finance team can open a discrepancy and see which line needs investigating.

</details>

<details>
<summary>📈 StockSmarts · Would you take 18% or 12%?</summary>

Imagine two stocks with annual returns of 18% and 12%, volatility of 30% and 10%, and a risk free rate of 6%. Which paid more per unit of risk?

<details>
<summary>Reveal the numbers</summary>

The 12% stock wins on the Sharpe ratio. It scores (12 − 6) / 10 = **0.60** versus (18 − 6) / 30 = **0.40**.

[Explore the Excel analysis](https://github.com/ItsjustDaniya/StockSmarts-Analysis)

</details>
</details>

<details>
<summary>🎧 Spotify · What does repeat listening tell us?</summary>

I’d put a song with 1,000 plays from 50 listeners next to one with 1,000 plays from 900. Same play count, very different stories about reach and replay.

[Explore the Python and Power BI project](https://github.com/ItsjustDaniya/Spotify-Trends-and-Listener-Behaviour-Analysis)

</details>

## Data detective

A dashboard says **120 people** submitted a project. Only **100 people** enrolled. Each submission has a unique ID, and people can submit again. What would you check first?

<details>
<summary>A · Count unique submission IDs</summary>

Still 120. A retry creates a new ID. Which ID stays the same?

</details>

<details>
<summary>B · Count unique people for this project</summary>

**Case solved.** Compare the row count with the number of distinct people.

```sql
SELECT COUNT(*) AS submissions,
       COUNT(DISTINCT user_id) AS people
FROM submissions
WHERE project_id = 42;
```

If you get 120 submissions from 90 enrolled people, participation is **90%**. The other 30 rows tell you about retries.

</details>

<details>
<summary>C · Cap the dashboard at 100%</summary>

That hides the clue. You’d report full participation even if ten people never submitted.

</details>

---

**Away from the keyboard** · Badminton, tennis, video games and detective novels. [Send me a mystery I won’t solve by chapter three.](https://www.linkedin.com/in/daniya-ghoshal-804a39285/)
